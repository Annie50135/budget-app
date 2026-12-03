
<script lang="ts">
  type Props = {
    availableBalance: number;
    totalIncome: number;
    totalSpent: number;
    leftToSpend: number;
    budgetUsedPercentage: number;
    budgetWarning: boolean;
    budgetExceeded: boolean;
    monthlySavings: number;
  };

  let {
    availableBalance,
    totalIncome,
    totalSpent,
    leftToSpend,
    budgetUsedPercentage,
    budgetWarning,
    budgetExceeded,
    monthlySavings
  }: Props = $props();

  let remainingPercentage = $derived(
    Math.max(0, 100 - budgetUsedPercentage)
  );
</script>

<section class="cards">
  <!-- Available Balance -->
  <article class="summary-card balance-card">
    <div class="card-top">
      <span>Available Balance</span>
      <span class="card-icon">👛</span>
    </div>
    <h1>₦{availableBalance.toLocaleString()}</h1>
    <p>Your current account balance</p>
  </article>

  <!-- Total Income -->
  <article class="summary-card">
    <div class="card-top">
      <span>Total Income</span>
      <span class="card-icon income-icon">💰</span>
    </div>
    <h1 class="income">₦{totalIncome.toLocaleString()}</h1>
    <p>Money received</p>
  </article>

  <!-- Total Expenses -->
  <article class="summary-card">
    <div class="card-top">
      <span>Total Expenses</span>
      <span class="card-icon expense-icon">💸</span>
    </div>
    <h1>₦{totalSpent.toLocaleString()}</h1>
    <p>Money spent</p>
  </article>

  <!-- Remaining Monthly Budget -->
  <article class="summary-card">
    <div class="card-top">
      <span>Remaining monthly budget</span>
      <span class="card-icon budget-icon">🐷</span>
    </div>

    <div class="remaining-progress">
      <div class="remaining-progress-track">
        <div
          class="remaining-progress-fill"
          style={`width: ${remainingPercentage}%`}
        ></div>
      </div>
      <small>{remainingPercentage.toFixed(1)}% of budget left</small>
    </div>

    <h1
      class:budget-safe={!budgetWarning}
      class:budget-caution={budgetWarning && !budgetExceeded}
      class:budget-danger={budgetExceeded}
    >
      ₦{leftToSpend.toLocaleString()}
    </h1>
    <p>Remaining monthly budget</p>
  </article>

  <!-- Monthly Savings -->
  <article class="summary-card">
    <div class="card-top">
      <span>Monthly Savings</span>
      <span class="card-icon income-icon">💎</span>
    </div>
    <h1 class:income={monthlySavings >= 0}>
      ₦{monthlySavings.toLocaleString()}
    </h1>
    <p>Income remaining after expenses</p>
  </article>
</section>

<style>
  .cards {
    display: grid;
    grid-template-columns: repeat(5, minmax(0, 1fr));
    gap: 18px;
    width: 100%;
  }

  .summary-card {
    background: white;
    padding: 22px;
    border: 1px solid #e8eee9;
    border-radius: 16px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.04);
    min-width: 0;
    min-height: 145px;
    display: flex;
    flex-direction: column;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }

  .summary-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 22px rgba(0, 0, 0, 0.08);
  }

  .card-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    color: #68756e;
    font-size: 14px;
  }

  .card-icon {
    width: 42px;
    height: 42px;
    flex-shrink: 0;
    display: grid;
    place-items: center;
    border-radius: 10px;
    background: #e5f4ec;
    color: #087443;
    font-size: 22px;
  }

  .income-icon,
  .expense-icon,
  .budget-icon {
    background: #e5f4ec;
    color: #087443;
  }

  .summary-card h1 {
    margin: 20px 0 8px;
    font-size: 25px;
    font-weight: 700;
    color: #073d2e;
    overflow-wrap: anywhere;
  }

  .summary-card p {
    margin: 0;
    color: #849089;
    font-size: 13px;
  }

  .summary-card h1.income,
  .summary-card h1.budget-safe {
    color: #087443;
  }

  .summary-card h1.budget-caution {
    color: #e09a20;
  }

  .summary-card h1.budget-danger {
    color: #dc3545;
  }

  .remaining-progress {
    margin-top: 14px;
  }

  .remaining-progress-track {
    width: 100%;
    height: 6px;
    background: #e8eee9;
    border-radius: 10px;
    overflow: hidden;
  }

  .remaining-progress-fill {
    height: 100%;
    background: #008d58;
    border-radius: 10px;
    transition: width 0.3s ease;
  }

  .remaining-progress small {
    display: block;
    margin-top: 7px;
    color: #64748b;
    font-size: 12px;
  }

  @media (max-width: 1100px) {
    .cards {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
  }

  @media (max-width: 800px) {
    .cards {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 550px) {
    .cards {
      grid-template-columns: 1fr;
    }
  }
</style>
