
<script lang="ts">
  type Budget = {
    name: string;
    limit: number;
    spent: number;
    percentage: number;
  };

  type Props = {
    budgetCategories: Budget[];
  };

  let { budgetCategories }: Props = $props();
</script>

<article class="budget-card">
  <h3>Key Budgets</h3>
  <p class="section-subtitle">Track your spending limits</p>
  <p>Budgets received: {budgetCategories.length}</p>

  {#each budgetCategories as budget (budget.name)}
    <div class="budget-item">
      <div class="budget-info">
        <span>{budget.name}</span>

        <strong>
          ₦{budget.spent.toLocaleString()}
          / ₦{budget.limit.toLocaleString()}
        </strong>
      </div>

      <div class="progress-track">
        <div
          class="progress-fill"
          class:over-budget={budget.spent > budget.limit}
          style={`width: ${budget.percentage}%`}
        ></div>
      </div>

      <small class:over-budget-text={budget.spent > budget.limit}>
        {Math.round((budget.spent / budget.limit) * 100)}% used

        {#if budget.spent > budget.limit}
          — Budget exceeded!
        {/if}
      </small>
    </div>
  {/each}
</article>

<style>
  .budget-card {
    background: white;
    padding: 22px;
    border-radius: 16px;
    box-shadow: 0 3px 14px rgba(0, 0, 0, 0.04);
  }

  h3 {
    margin-top: 0;
    color: #073d2e;
    font-size: 17px;
  }

  .section-subtitle {
    color: #89958e;
    font-size: 13px;
    margin-bottom: 25px;
  }

  .budget-item {
    margin-bottom: 23px;
  }

  .budget-info {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    margin-bottom: 10px;
    font-size: 12px;
  }

  .budget-info span {
    color: #58665e;
  }

  .budget-info strong {
    color: #073d2e;
  }

  .progress-track {
    width: 100%;
    height: 10px;
    background: #edf2ef;
    border-radius: 20px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #008d58, #39bd83);
    border-radius: 20px;
    transition: width 0.4s ease;
  }

  .progress-fill.over-budget {
    background: #dc3545;
  }

  .budget-item small {
    display: block;
    margin-top: 7px;
    color: #89958e;
    font-size: 11px;
  }

  .budget-item small.over-budget-text {
    color: #dc3545;
    font-weight: 600;
  }
</style>
