<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Set a budget and place recommended restock orders based on forecasted demand.</p>
    </div>

    <div v-if="loading" class="loading">Loading demand forecasts...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget slider -->
      <div class="card budget-card">
        <div class="budget-header">
          <div class="budget-label">Available Budget</div>
          <div class="budget-value">${{ budget.toLocaleString() }}</div>
        </div>
        <input
          type="range"
          class="budget-slider"
          :min="0"
          :max="maxBudget"
          :step="500"
          v-model.number="budget"
        />
        <div class="budget-ticks">
          <span>$0</span>
          <span>${{ (maxBudget / 2).toLocaleString() }}</span>
          <span>${{ maxBudget.toLocaleString() }}</span>
        </div>
      </div>

      <!-- Summary stats -->
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">Items Recommended</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">Projected Cost</div>
          <div class="stat-value">${{ projectedCost.toLocaleString() }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">Budget Remaining</div>
          <div class="stat-value">${{ budgetRemaining.toLocaleString() }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Longest Lead Time</div>
          <div class="stat-value">{{ longestLeadTime }}<span class="stat-unit"> days</span></div>
        </div>
      </div>

      <!-- Recommendations table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Restock ({{ recommendations.length }})</h3>
          <button
            class="btn-primary"
            :disabled="recommendations.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Placing order...' : 'Place Order' }}
          </button>
        </div>

        <div v-if="toast" :class="['toast', toast.type]">{{ toast.msg }}</div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No items fit within this budget. Increase the budget or add more demand forecasts.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item</th>
                <th>Category</th>
                <th>Forecast Gap</th>
                <th>Qty to Order</th>
                <th>Unit Cost</th>
                <th>Line Total</th>
                <th>Lead Time</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="r in recommendations" :key="r.sku">
                <td><strong>{{ r.sku }}</strong></td>
                <td>{{ r.name }}</td>
                <td>{{ r.category }}</td>
                <td>{{ r.gap }}</td>
                <td>
                  <strong>{{ r.qty }}</strong>
                  <span v-if="r.qty < r.gap" class="partial-tag" title="Quantity reduced to fit budget">
                    partial
                  </span>
                </td>
                <td>${{ r.unit_cost.toFixed(2) }}</td>
                <td><strong>${{ r.line_total.toLocaleString(undefined, { maximumFractionDigits: 2 }) }}</strong></td>
                <td>
                  <span class="badge info">{{ r.lead_time_days }}d</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { api } from '../api'

// Mirrors the backend LEAD_TIMES map (server/main.py). Used only for the
// preview shown to the user; the backend re-computes the authoritative value
// when the order is created.
const LEAD_TIMES = {
  'Circuit Boards': 14,
  'Sensors': 7,
  'Actuators': 10,
  'Controllers': 21,
  'Power Supplies': 10,
}
const DEFAULT_LEAD_TIME = 14

export default {
  name: 'Restocking',
  setup() {
    const router = useRouter()
    const loading = ref(true)
    const submitting = ref(false)
    const error = ref(null)
    const forecasts = ref([])
    const maxBudget = 50000
    const budget = ref(10000)
    const toast = ref(null)

    const loadForecasts = async () => {
      try {
        loading.value = true
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
      } finally {
        loading.value = false
      }
    }

    // Greedy-by-demand-gap: sort candidates by forecast gap descending, fill
    // the cart with full quantities until the next item wouldn't fit; at that
    // point allow a partial quantity of the next item so the budget isn't
    // wasted. Anything after that is skipped.
    const recommendations = computed(() => {
      const candidates = forecasts.value
        .map(f => {
          const gap = Math.max(0, f.forecasted_demand - f.current_demand)
          if (gap === 0 || f.unit_cost == null) return null
          const category = f.category || 'Unknown'
          return {
            sku: f.item_sku,
            name: f.item_name,
            category,
            gap,
            unit_cost: f.unit_cost,
            lead_time_days: LEAD_TIMES[category] ?? DEFAULT_LEAD_TIME,
          }
        })
        .filter(Boolean)
        .sort((a, b) => b.gap - a.gap)

      const picked = []
      let remaining = budget.value
      for (const c of candidates) {
        if (remaining <= 0) break
        const fullLine = c.gap * c.unit_cost
        if (fullLine <= remaining) {
          picked.push({ ...c, qty: c.gap, line_total: fullLine })
          remaining -= fullLine
        } else {
          // Partial qty on the boundary item — avoids leaving budget unspent.
          const qty = Math.floor(remaining / c.unit_cost)
          if (qty > 0) {
            picked.push({ ...c, qty, line_total: qty * c.unit_cost })
            remaining = 0
          }
        }
      }
      return picked
    })

    const projectedCost = computed(() =>
      recommendations.value.reduce((sum, r) => sum + r.line_total, 0)
    )
    const budgetRemaining = computed(() =>
      Math.max(0, budget.value - projectedCost.value)
    )
    const longestLeadTime = computed(() =>
      recommendations.value.reduce((max, r) => Math.max(max, r.lead_time_days), 0)
    )

    const showToast = (msg, type = 'success') => {
      toast.value = { msg, type }
      setTimeout(() => { toast.value = null }, 2500)
    }

    const placeOrder = async () => {
      if (recommendations.value.length === 0) return
      submitting.value = true
      try {
        // Submit each recommendation as its own PO; backend computes ETA
        // from category lead time and persists to purchase_orders.json.
        for (const r of recommendations.value) {
          await api.createPurchaseOrder({
            item_sku: r.sku,
            item_name: r.name,
            category: r.category,
            supplier_name: 'Default Supplier',
            quantity: r.qty,
            unit_cost: r.unit_cost,
          })
        }
        showToast(`Placed ${recommendations.value.length} order(s). Redirecting...`)
        setTimeout(() => router.push('/orders'), 1000)
      } catch (err) {
        showToast('Failed to place order: ' + (err.message || 'unknown error'), 'error')
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadForecasts)

    return {
      loading,
      submitting,
      error,
      budget,
      maxBudget,
      recommendations,
      projectedCost,
      budgetRemaining,
      longestLeadTime,
      toast,
      placeOrder,
    }
  }
}
</script>

<style scoped>
.budget-card {
  padding: 1.5rem 1.75rem;
}

.budget-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 1rem;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  font-variant-numeric: tabular-nums;
}

.budget-slider {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(37, 99, 235, 0.4);
  transition: transform 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  transform: scale(1.15);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
  box-shadow: 0 2px 6px rgba(37, 99, 235, 0.4);
}

.budget-ticks {
  display: flex;
  justify-content: space-between;
  margin-top: 0.625rem;
  font-size: 0.75rem;
  color: #94a3b8;
  font-family: 'SF Mono', Monaco, monospace;
}

.stat-unit {
  font-size: 1rem;
  font-weight: 500;
  color: #64748b;
  margin-left: 0.25rem;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.25rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}

.partial-tag {
  display: inline-block;
  margin-left: 0.5rem;
  padding: 1px 6px;
  border-radius: 3px;
  background: #fed7aa;
  color: #92400e;
  font-size: 0.688rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.03em;
}

.empty-state {
  padding: 2.5rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
  background: #f8fafc;
  border-radius: 8px;
}

.toast {
  padding: 0.75rem 1rem;
  border-radius: 6px;
  margin-bottom: 1rem;
  font-size: 0.875rem;
  font-weight: 500;
}

.toast.success {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #6ee7b7;
}

.toast.error {
  background: #fee2e2;
  color: #991b1b;
  border: 1px solid #fca5a5;
}
</style>
