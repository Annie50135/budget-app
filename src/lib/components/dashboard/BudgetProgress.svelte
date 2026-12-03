<script lang="ts">
  type Props = {
    budgetUsedPercentage: number;
    totalSpent: number;
    monthlyBudget: number;
    newBudget: number;
    showBudgetForm: boolean;
    budgetWarning: boolean;
    budgetExceeded: boolean;
  };

  let {
    budgetUsedPercentage,
    totalSpent,
    monthlyBudget = $bindable(),
    newBudget = $bindable(),
    showBudgetForm = $bindable(),
    budgetWarning,
    budgetExceeded
  }: Props = $props();
</script>
<section class="budget-progress">
  <div class="progress-heading">
    <div>
      <h3>Monthly Spending Progress</h3>
      <p>Track how much of your monthly budget you've used.</p>
    </div>

    <div class="budget-edit">
      <strong>{budgetUsedPercentage.toFixed(1)}%</strong>
      <button onclick={() => showBudgetForm = !showBudgetForm}>
        Edit Budget
      </button>
    </div>
  </div>

  {#if showBudgetForm}
    <div class="budget-edit-form">
      <label for="monthly-budget">New Monthly Budget (₦)</label>
      <input
        id="monthly-budget"
        type="number"
        bind:value={newBudget}
        min="1"
        placeholder="Enter your monthly budget"
      />
      <button
        onclick={() => {
          if (Number(newBudget) > 0) {
            monthlyBudget = Number(newBudget);
            showBudgetForm = false;
          }
        }}
      >
        Save Budget
      </button>
      <button onclick={() => showBudgetForm = false}>
        Cancel
      </button>
    </div>
  {/if}

  <div class="progress-track">
    <div
      class="progress-fill"
      class:warning={budgetWarning}
      class:danger={budgetExceeded}
      style={`width: ${Math.min(budgetUsedPercentage, 100)}%`}
    ></div>
  </div>

  <div class="progress-details">
    <span>₦{totalSpent.toLocaleString()} spent</span>
    <span>₦{monthlyBudget.toLocaleString()} budget</span>
  </div>

  {#if budgetExceeded}
    <div class="budget-exceeded">
      🚨 Budget exceeded! You have spent more than your monthly budget.
    </div>
  {:else if budgetWarning}
    <div class="budget-warning">
      ⚠️ Warning: You have used 80% or more of your monthly budget. Watch your spending!
    </div>
  {/if}
</section>
<style>
  .budget-progress {
    background: white;
    padding: 24px;
    border-radius: 16px;
    border: 1px solid #e8eeeb;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
    margin-top: 22px;
    margin-bottom: 25px;
  }

  .progress-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-bottom: 18px;
  }

  .progress-heading h3 {
    color: #073d2e;
    font-size: 18px;
    margin: 0 0 6px;
  }

  .progress-heading p {
    color: #718078;
    font-size: 14px;
    margin: 0;
  }

  .budget-edit {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .budget-edit strong {
    color: #008d58;
    font-size: 22px;
  }

  .budget-edit button,
  .budget-edit-form button {
    background: #008d58;
    color: white;
    border: none;
    padding: 9px 15px;
    border-radius: 7px;
    font-weight: 600;
    cursor: pointer;
  }

  .budget-edit-form {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    padding: 15px;
    margin-top: 15px;
    background: #f5f8f6;
    border-radius: 10px;
  }

  .budget-edit-form label {
    font-weight: 600;
    color: #34443d;
  }

  .budget-edit-form input {
    padding: 10px;
    border: 1px solid #d5ded8;
    border-radius: 7px;
    outline: none;
    max-width: 220px;
  }

  .budget-edit-form button:last-child {
    background: #e9eeeb;
    color: #444;
  }

  .progress-track {
    width: 100%;
    height: 12px;
    background: #e8eeeb;
    border-radius: 20px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #008d58, #39bd83);
    border-radius: 20px;
    transition: width 0.4s ease;
  }

  .progress-fill.warning {
    background: #f59e0b;
  }

  .progress-fill.danger {
    background: #dc2626;
  }

  .progress-details {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    margin-top: 12px;
    color: #718078;
    font-size: 13px;
    font-weight: 500;
  }

  .budget-warning {
    margin-top: 18px;
    padding: 13px 16px;
    background: #fff4e5;
    border: 1px solid #f3c77b;
    border-radius: 9px;
    color: #9a5b00;
    font-size: 13px;
    font-weight: 600;
    line-height: 1.5;
  }

  .budget-exceeded {
    margin-top: 18px;
    padding: 13px 16px;
    background: #ffe8e8;
    border: 1px solid #e05252;
    border-radius: 9px;
    color: #bd2525;
    font-size: 13px;
    font-weight: 600;
    line-height: 1.5;
  }

  @media (max-width: 600px) {
    .progress-heading {
      align-items: flex-start;
      flex-direction: column;
    }

    .budget-edit-form {
      align-items: stretch;
      flex-direction: column;
    }

    .budget-edit-form input {
      max-width: none;
      width: 100%;
    }

    .progress-details {
      flex-wrap: wrap;
    }
  }
</style>