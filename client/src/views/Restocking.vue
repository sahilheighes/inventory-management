<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your available budget and we'll recommend items to restock based on demand forecasts.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- ORDER CONFIRMED BANNER -->
      <div v-if="orderPlaced" class="order-confirmed">
        <div>
          <h3>Order Confirmed</h3>
          <p>Order {{ lastOrder.order_number }} placed successfully. Expected delivery: {{ formatDate(lastOrder.expected_delivery) }}</p>
        </div>
        <button class="btn-secondary" @click="orderPlaced = false">Place Another Order</button>
      </div>

      <!-- BUDGET CARD -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">Budget Configuration</h3>
        </div>
        <div class="budget-controls">
          <div class="slider-row">
            <label>Available Budget</label>
            <span class="budget-display">${{ budget.toLocaleString() }}</span>
          </div>
          <input
            type="range"
            v-model.number="budget"
            min="5000"
            max="500000"
            step="5000"
            class="budget-slider"
          />
          <div class="slider-labels">
            <span>$5,000</span>
            <span>$500,000</span>
          </div>
        </div>
        <div class="budget-summary">
          <div class="summary-item">
            <span class="summary-label">Items Selected</span>
            <span class="summary-value">{{ budgetSummary.itemCount }}</span>
          </div>
          <div class="summary-item">
            <span class="summary-label">Total Cost</span>
            <span class="summary-value">${{ budgetSummary.totalCost.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}</span>
          </div>
          <div class="summary-item">
            <span class="summary-label">Remaining Budget</span>
            <span class="summary-value" :class="{ 'remaining-positive': budgetSummary.remaining > 0 }">
              ${{ budgetSummary.remaining.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}
            </span>
          </div>
        </div>
      </div>

      <!-- RECOMMENDATIONS CARD -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ recommendations.length }})</h3>
          <button
            class="btn-primary"
            :disabled="recommendations.length === 0 || placing || orderPlaced"
            @click="placeOrder"
          >
            {{ placing ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No items can be restocked within the current budget. Try increasing your budget.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Current Demand</th>
                <th>Forecasted</th>
                <th>Restock Qty</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.id">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td><span :class="['badge', item.trend]">{{ item.trend }}</span></td>
                <td>{{ item.current_demand.toLocaleString() }}</td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td><strong>{{ item.restockQty.toLocaleString() }}</strong></td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td><strong>${{ item.restockCost.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}</strong></td>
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
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(100000)
    const placing = ref(false)
    const orderPlaced = ref(false)
    const lastOrder = ref(null)
    const loading = ref(true)
    const error = ref(null)
    const allForecasts = ref([])
    const inventoryItems = ref([])

    const costMap = computed(() => {
      const map = {}
      inventoryItems.value.forEach(item => {
        map[item.sku] = item.unit_cost
      })
      return map
    })

    const inventoryMap = computed(() => {
      const map = {}
      inventoryItems.value.forEach(item => {
        map[item.sku] = item
      })
      return map
    })

    const recommendations = computed(() => {
      const trendPriority = { increasing: 0, stable: 1, decreasing: 2 }

      const candidates = allForecasts.value
        .filter(f => f.forecasted_demand > f.current_demand && costMap.value[f.item_sku] !== undefined)
        .map(f => {
          const restockQty = f.forecasted_demand - f.current_demand
          const unit_cost = costMap.value[f.item_sku]
          const restockCost = restockQty * unit_cost
          return { ...f, restockQty, unit_cost, restockCost }
        })
        .sort((a, b) => (trendPriority[a.trend] ?? 99) - (trendPriority[b.trend] ?? 99))

      const selected = []
      let remaining = budget.value

      for (const item of candidates) {
        if (item.restockCost <= remaining) {
          selected.push(item)
          remaining -= item.restockCost
        }
      }

      return selected
    })

    const budgetSummary = computed(() => {
      const totalCost = recommendations.value.reduce((sum, item) => sum + item.restockCost, 0)
      return {
        itemCount: recommendations.value.length,
        totalCost,
        remaining: budget.value - totalCost
      }
    })

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null

        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({})
        ])

        allForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      placing.value = true
      try {
        const items = recommendations.value.map(r => ({
          sku: r.item_sku,
          name: r.item_name,
          quantity: r.restockQty,
          unit_cost: r.unit_cost,
          category: inventoryMap.value[r.item_sku]?.category || '',
          warehouse: inventoryMap.value[r.item_sku]?.warehouse || ''
        }))
        const order = await api.submitRestockingOrder(items)
        lastOrder.value = order
        orderPlaced.value = true
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        placing.value = false
      }
    }

    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric'
      })
    }

    onMounted(loadData)

    return {
      budget,
      placing,
      orderPlaced,
      lastOrder,
      loading,
      error,
      recommendations,
      budgetSummary,
      placeOrder,
      formatDate
    }
  }
}
</script>

<style scoped>
.budget-controls {
  padding: 0.25rem 0;
}

.slider-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: #2563eb;
  margin: 0.75rem 0;
  cursor: pointer;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #64748b;
}

.budget-summary {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-top: 1.25rem;
  padding-top: 1.25rem;
  border-top: 1px solid #e2e8f0;
}

.summary-item {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.summary-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  color: #64748b;
  font-weight: 600;
}

.summary-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.remaining-positive {
  color: #059669;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.5rem 1.25rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-secondary {
  background: white;
  border: 1px solid #e2e8f0;
  padding: 0.5rem 1.25rem;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
}

.order-confirmed {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 10px;
  padding: 1.25rem;
  margin-bottom: 1.25rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.order-confirmed h3 {
  color: #065f46;
  font-weight: 700;
  margin-bottom: 0.25rem;
}

.order-confirmed p {
  color: #047857;
  font-size: 0.875rem;
}
</style>
