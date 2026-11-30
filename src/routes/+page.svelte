
<script>
import { onMount } from 'svelte';

  let activePage = $state('Dashboard');
  let currentHour = new Date().getHours();
  let greeting = currentHour < 12
  ? 'Good morning!'
  : currentHour < 17
    ? 'Good afternoon!'
    : 'Good evening!';
  let showForm = $state(false);
  let showBudgetForm = $state(false);
  let newBudget = $state(350000);
  let mobileMenu = $state(false);
  let transactions = $state([
  { name: 'Salary', category: 'Income', amount: 450000 },
  { name: 'Groceries', category: 'Food', amount: -18400 },
  { name: 'Miscellaneous', category: 'Others', amount: -6000 },
  { name: 'Freelance design', category: 'Income', amount: 85000 }
]);

onMount(() => {
  const savedTransactions = localStorage.getItem('pennywise-transactions');
  const savedBudget = localStorage.getItem('pennywise-monthly-budget');

  if (savedTransactions) {
    transactions = JSON.parse(savedTransactions);
  }

  if (savedBudget) {
    monthlyBudget = Number(savedBudget);
  }
});

  let availableBalance = $derived(
  transactions.reduce((total, transaction) => total + transaction.amount, 0)
);

let totalSpent = $derived(
  transactions.reduce((total, transaction) => {
    return transaction.amount < 0
      ? total + Math.abs(transaction.amount)
      : total;
  }, 0)
);

let totalIncome = $derived(
  transactions.reduce((total, transaction) => {
    return transaction.amount > 0
      ? total + transaction.amount
      : total;
  }, 0)
);
let monthlySavings = $derived(totalIncome - totalSpent);
let monthlyBudget = $state(350000);
$effect(() => {
  localStorage.setItem(
    'pennywise-monthly-budget',
    String(monthlyBudget)
  );
});
let leftToSpend = $derived(monthlyBudget - totalSpent);
let budgetUsedPercentage = $derived(
  monthlyBudget > 0
    ? Math.min((totalSpent / monthlyBudget) * 100, 100)
    : 0
);
let budgetWarning = $derived(totalSpent >= monthlyBudget * 0.8);
let budgetExceeded = $derived(totalSpent > monthlyBudget);
let budgetHealth = $derived(
  budgetExceeded
    ? 'Over Budget'
    : budgetWarning
      ? 'Needs Attention'
      : 'Healthy'
);
const budgetLimits = [
  { name: 'Rent', limit: 100000 },
  { name: 'Food', limit: 50000 },
  { name: 'Transport', limit: 30000 }
];

let budgetCategories = $derived(
  budgetLimits.map((budget) => {
    const spent = transactions.reduce((total, transaction) => {
      if (
        transaction.category === budget.name &&
        transaction.amount < 0
      ) {
        return total + Math.abs(transaction.amount);
      }

      return total;
    }, 0);

    return {
      ...budget,
      spent,
      percentage: Math.min((spent / budget.limit) * 100, 100)
    };
  })
);

let spendingCategories = $derived(
  ['Food', 'Rent', 'Transport', 'Utilities', 'Others'].map((category) => {
    const spent = transactions.reduce((total, transaction) => {
      if (
        transaction.category === category &&
        transaction.amount < 0
      ) {
        return total + Math.abs(transaction.amount);
      }

      return total;
    }, 0);

    return {
      name: category,
      spent
    };
  })
);

let filteredTransactions = $derived(
  transactions.filter((transaction) => {
    const matchesSearch = transaction.name
      .toLowerCase()
      .includes(searchTerm.toLowerCase());

    const matchesFilter =
      transactionFilter === 'All' ||
      (transactionFilter === 'Income' && transaction.amount > 0) ||
      (transactionFilter === 'Expense' && transaction.amount < 0);

    return matchesSearch && matchesFilter;
  })
);

let newName = $state('');
let newAmount = $state('');
let newCategory = $state('Food');
let newType = $state('Expense');

let searchTerm = $state('');
let transactionFilter = $state('All');

  const pages = [
    'Dashboard',
    'Transactions',
    'Budgets',
    'Savings Goals',
    'Reports',
    'Settings'
  ];

 
function addTransaction(event) {
  event.preventDefault();

  if (!newName.trim() || !newAmount || Number(newAmount) <= 0) {
    return;
  }

  const amount = Number(newAmount);

  const signedAmount = newType === 'Income'
    ? amount
    : -amount;

  const newTransaction = {
    name: newName.trim(),
    category: newCategory,
    amount: signedAmount,
    date: new Date().toLocaleDateString(),
    time: new Date().toLocaleTimeString()
  };

  transactions = [newTransaction, ...transactions];

  localStorage.setItem(
    'pennywise-transactions',
    JSON.stringify(transactions)
  );

  newName = '';
  newAmount = '';
  newCategory = 'Food';
  newType = 'Expense';
  showForm = false;
}

function deleteTransaction(index) {
  transactions = transactions.filter((_, i) => i !== index);

  localStorage.setItem(
    'pennywise-transactions',
    JSON.stringify(transactions)
  );
}

</script>

<div class="app">
  <aside class:open={mobileMenu} class="sidebar">
    <h2>PennyWise</h2>

    {#each pages as page}
      <button
        class:active={activePage === page}
        onclick={() => {
          activePage = page;
          mobileMenu = false;
        }}
      >
        {page}
      </button>
    {/each}
  </aside>

  <main class="main">
    <header>
      <button class="menu" onclick={() => mobileMenu = !mobileMenu}>
        ☰
      </button>

      <h2>{activePage}</h2>

      <button class="add" onclick={() => showForm = true}>
        + Add Transaction
      </button>
    </header>

    {#if activePage === 'Dashboard'}
    <section class="welcome">
  <div>
    <h1>{greeting}</h1>
    <p>Here's what's happening with your money today.</p>
  </div>

  <div class="welcome-date">
    {new Date().toLocaleDateString('en-NG', {
      weekday: 'long',
      day: 'numeric',
      month: 'long',
      year: 'numeric'
    })}
  </div>
</section>
    
<section class="cards">
  <article class="summary-card balance-card">
    <div class="card-top">
      <span>Available Balance</span>
      <span class="card-icon">
 <span class="card-icon">👛</span>
</span>
    </div>
    <h1>₦{availableBalance.toLocaleString()}</h1>
    <p>Your current account balance</p>
  </article>

  <article class="summary-card">
    <div class="card-top">
      <span>Total Income</span>
      <span class="card-icon income-icon">💰</span>
    </div>
    <h1 class="income">₦{totalIncome.toLocaleString()}</h1>
    <p>Money received</p>
  </article>

  <article class="summary-card">
    <div class="card-top">
      <span>Total Expenses</span>
    <span class="card-icon expense-icon">💸</span>
    </div>
    <h1>₦{totalSpent.toLocaleString()}</h1>
    <p>Money spent</p>
  </article>

  <article class="summary-card">
    <div class="card-top">
     <p>Remaining monthly budget</p>

<div class="remaining-progress">
  <div class="remaining-progress-track">
    <div
      class="remaining-progress-fill"
      style={`width: ${Math.max(0, 100 - budgetUsedPercentage)}%`}
    ></div>
  </div>
  <small>{Math.max(0, 100 - budgetUsedPercentage).toFixed(1)}% of budget left</small>
</div>
      <span class="card-icon budget-icon">🐷</span>
    </div>
    <h1
  class:budget-safe={!budgetWarning}
  class:budget-caution={budgetWarning && !budgetExceeded}
  class:budget-danger={budgetExceeded}
>₦{leftToSpend.toLocaleString()}</h1>
    <p>Remaining monthly budget</p>
  </article>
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
    <label>New Monthly Budget (₦)</label>
    <input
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
  class:warning={budgetUsedPercentage >= 80 && budgetUsedPercentage <= 100}
  class:danger={budgetUsedPercentage > 100}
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
<section class="health-card">
  <div>
    <h3>Monthly Budget Health</h3>
    <p>Your current financial position</p>
  </div>

  <strong
    class:health-safe={budgetHealth === 'Healthy'}
    class:health-warning={budgetHealth === 'Needs Attention'}
    class:health-danger={budgetHealth === 'Over Budget'}
  >
    {budgetHealth}
  </strong>
</section>
      <section class="content">
        <article class="spending-card">
  <h3>Spending by Category</h3>
  <p class="section-subtitle">Your actual spending breakdown</p>

  {#each spendingCategories as category}
    <div class="category-item">
      <div class="category-info">
        <span>{category.name}</span>
        <strong>₦{category.spent.toLocaleString()}</strong>
      </div>

      <div class="progress-track">
        <div
          class="progress-fill"
          style={`width: ${totalSpent > 0 ? (category.spent / totalSpent) * 100 : 0}%`}
        ></div>
      </div>
    </div>
  {/each}
</article>

        <article class="comparison-card">
  <h3>Income vs Expenses</h3>
  <p class="section-subtitle">Your financial overview</p>

  <div class="comparison-item">
    <div class="comparison-label">
      <span>Income</span>
      <strong class="income">₦{totalIncome.toLocaleString()}</strong>
    </div>
    <div class="comparison-track">
     <div
  class="comparison-income"
  style={`width: ${Math.max(totalIncome, totalSpent) > 0 ? (totalIncome / Math.max(totalIncome, totalSpent)) * 100 : 0}%`}
></div>
    </div>
  </div>

  <div class="comparison-item">
    <div class="comparison-label">
      <span>Expenses</span>
      <strong class="expense-text">₦{totalSpent.toLocaleString()}</strong>
    </div>
    <div class="comparison-track">
      <div
  class="comparison-expense"
  style={`width: ${Math.max(totalIncome, totalSpent) > 0 ? (totalSpent / Math.max(totalIncome, totalSpent)) * 100 : 0}%`}
></div>
    </div>
  </div>

  <div class="comparison-summary">
    <span>Net balance</span>
    <strong>₦{availableBalance.toLocaleString()}</strong>
  </div>
</article>
    <article class="budget-card">
  <h3>Key Budgets</h3>
  <p class="section-subtitle">Track your spending limits</p>

  {#each budgetCategories as budget}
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

      <small>
        {Math.round((budget.spent / budget.limit) * 100)}% used
        {#if budget.spent > budget.limit}
          — Budget exceeded!
        {/if}
      </small>
    </div>
  {/each}
</article>    
      </section>

      <section class="bottom">
        <article>
          <h3>Recent Transactions</h3>

          {#each transactions as transaction, index}
  <div class="transaction">
    <span>
      {transaction.name}
      <small>
  {transaction.category}
  • {transaction.date || 'Previous transaction'}
  • {transaction.time || 'Time unavailable'}
</small>
    </span>

    <strong class:income={transaction.amount > 0}>
      {transaction.amount < 0 ? '-' : '+'}
      ₦{Math.abs(transaction.amount).toLocaleString()}
    </strong>

    <button
      class="delete"
      onclick={() => deleteTransaction(index)}
    >
      Delete
    </button>
  </div>
 {/each}
 </article>

        <article>
          <h3>Savings Goals</h3>
          <p>Emergency Fund — ₦92,000</p>
          <p>House Rent — ₦85,000</p>
          <p>New Laptop — ₦33,000</p>
        </article>
      </section>

    {:else if activePage === 'Transactions'}
      <section class="other-page">
        <h2>All Transactions</h2>
<div class="transaction-tools">
  <input
    type="search"
    bind:value={searchTerm}
    placeholder="Search transactions..."
  />

  <select bind:value={transactionFilter}>
    <option value="All">All Transactions</option>
    <option value="Income">Income Only</option>
    <option value="Expense">Expenses Only</option>
  </select>
</div>
        {#each filteredTransactions as transaction, index}
          <div class="transaction">
            <span>
       {transaction.name}
  <small>
  {transaction.category}
  • {transaction.date || 'Previous transaction'}
  • {transaction.time || 'Time unavailable'}
</small>
     </span>

            <strong class:income={transaction.amount > 0}>
              {transaction.amount < 0 ? '-' : '+'}
              ₦{Math.abs(transaction.amount).toLocaleString()}
            </strong>

            <button
              class="delete"
              onclick={() => deleteTransaction(transactions.indexOf(transaction))}
            >
              Delete
            </button>
          </div>
        {/each}
      </section>
    {:else}
      <section class="other-page">
        <h2>{activePage}</h2>
        <p>You are now viewing the {activePage} section.</p>
        <button class="add" onclick={() => activePage = 'Dashboard'}>
          Back to Dashboard
        </button>
      </section>
    {/if}
  </main>
</div>

{#if showForm}
  <div class="overlay">
    <form onsubmit={addTransaction}>
      <h2>Add Transaction</h2>
<label>Transaction type</label>

<div class="type-options">
  <button
    type="button"
    class:chosen-income={newType === 'Income'}
    onclick={() => newType = 'Income'}
  >
    + Income
  </button>


  <button
    type="button"
    class:chosen-expense={newType === 'Expense'}
    onclick={() => newType = 'Expense'}
  >
    - Expense
  </button>
</div>

      <label>Transaction name</label>
      <input bind:value={newName} placeholder="e.g. Food" required />

      <label>Amount (₦)</label>
      <input type="number" bind:value={newAmount}
        placeholder="Enter amount" required />

      <label>Category</label>
      <select bind:value={newCategory}>
        <option>Food</option>
        <option>Transport</option>
        <option>Income</option>
        <option>Rent</option>
        <option>Others</option>
      </select>

    <div class="form-actions">
  <button class="save-button" type="submit">
    Save Transaction
  </button>

  <button
    class="cancel-button"
    type="button"
    onclick={() => showForm = false}
  >
    Cancel
  </button>
    </div>
  </form>
  </div>
{/if}

<style>
  * {
    box-sizing: border-box;
  }

  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f3f7f5;
  }

  .app {
    display: flex;
    min-height: 100vh;
  }

  .sidebar {
    background: #073d2e;
    color: white;
    width: 220px;
    padding: 25px 15px;
    flex-shrink: 0;
  }

  .sidebar h2 {
    margin-bottom: 35px;
  }

  .sidebar button {
    display: block;
    width: 100%;
    padding: 14px;
    margin: 8px 0;
    border: none;
    border-radius: 10px;
    background: transparent;
    color: white;
    text-align: left;
    cursor: pointer;
  }

  .sidebar button.active {
    background: #008d58;
  }

  .main {
    flex: 1;
    min-width: 0;
    padding: 25px;
  }

  header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 25px;
  }

 .cards {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 18px;
}

.cards article {
  background: white;
  padding: 22px;
  border-radius: 16px;
  min-width: 0;
  border: 1px solid #e8eeeb;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  min-height: 145px;
  display: flex;
  flex-direction: column;
}

.cards article:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

 .cards article h1 {
  font-size: 27px;
  font-weight: 700;
  color: #073d2e;
  margin-top: 12px;
  margin-bottom: 8px;
}
.cards article p {
  color: #718078;
  font-size: 14px;
  font-weight: 500;
  margin-bottom: 6px;
}
  .content {
    display: grid;
    grid-template-columns: 1fr 1.3fr 1fr;
    gap: 18px;
    margin-top: 25px;
  }

  .bottom {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 18px;
    margin-top: 25px;
  }

  




.transaction {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 18px;
  padding: 20px 16px;
  border-bottom: 1px solid #edf1ee;
  border-radius: 10px;
  transition: background 0.2s ease;
}

.transaction:hover {
  background: #f7faf8;
}

.transaction span {
  flex: 1;
  min-width: 0;
  font-size: 14px;
  font-weight: 600;
  color: #263b32;
}

.transaction small {
  display: block;
  color: #89968f;
  font-size: 12px;
  font-weight: 400;
  margin-top: 7px;
  line-height: 1.6;
}

.transaction strong {
  font-size: 14px;
  font-weight: 700;
  color: #dc5555;
  white-space: nowrap;
}

.transaction strong.income {
  color: #078653;
}

.transaction .delete {
  background: transparent;
  color: #d9534f;
  border: 1px solid #f0cccc;
  padding: 7px 12px;
  border-radius: 7px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 600;
  transition: all 0.2s ease;
}

.transaction .delete:hover {
  background: #d9534f;
  color: white;
  border-color: #d9534f;
}

  .income {
    color: green;
  }

  .add {
  background: #008d58;
  color: white;
  padding: 12px 18px;
  border: none;
  border-radius: 9px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, transform 0.2s ease;
}

.add:hover {
  background: #006b43;
  transform: translateY(-1px);
}

.delete {
  background: #dc3545;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 6px;
  cursor: pointer;
}

  button {
    cursor: pointer;
  }

  .overlay {
    position: fixed;
    inset: 0;
    background: #0008;
    display: grid;
    place-items: center;
    padding: 15px;
  }

  form {
    background: white;
    padding: 25px;
    border-radius: 15px;
    width: 100%;
    max-width: 400px;
    display: grid;
    gap: 12px;
  }

  input, select {
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 7px;
    width: 100%;
  }

  .menu {
    display: none;
  }


/* Tablet responsiveness */
@media (max-width: 1000px) {
  .sidebar {
    width: 190px;
  }

  .cards {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .content {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .content article:last-child {
    grid-column: span 2;
  }
}

/* Mobile responsiveness */
@media (max-width: 650px) {
  .sidebar {
    display: none;
  }

  .sidebar.open {
    display: block;
    position: fixed;
    z-index: 100;
    inset: 0 auto 0 0;
    width: 250px;
    height: 100vh;
  }

  .menu {
    display: block;
  }

  .main {
    width: 100%;
    padding: 12px;
  }

  header {
    flex-wrap: wrap;
    gap: 10px;
  }

  header h2 {
    font-size: 22px;
  }

  .cards,
  .content,
  .bottom {
    grid-template-columns: minmax(0, 1fr);
  }

  .content article:last-child {
    grid-column: auto;
  }

  article {
    padding: 16px;
  }

  article h1 {
    font-size: 22px;
  }

  .transaction {
    flex-wrap: wrap;
  }

  .transaction strong {
    margin-left: auto;
  }

  .overlay form {
    max-height: 90vh;
    overflow-y: auto;
  }
}

/* Small mobile screens */
@media (max-width: 380px) {
  .main {
    padding: 8px;
  }

  .cards {
    gap: 10px;
  }

  .add {
    padding: 10px;
    font-size: 13px;
  }

  .transaction {
    font-size: 13px;
  }
}
 
 .type-options {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 10px;
}

.type-options button {
  padding: 13px;
  border: 1px solid #ddd;
  border-radius: 9px;
  background: #f5f5f5;
  font-weight: 600;
  cursor: pointer;
}

.type-options .chosen-income {
  background: #d9f5e7;
  color: #087443;
  border: 2px solid #008d58;
}

.type-options .chosen-expense {
  background: #ffe2e2;
  color: #bd2525;
  border: 2px solid #dc3545;
}

form h2 {
  margin-top: 0;
  color: #073d2e;
}

form label {
  font-weight: 600;
  color: #34443d;
}

input:focus,
select:focus {
  outline: none;
  border-color: #008d58;
  box-shadow: 0 0 0 3px #008d5820;
}

article {
  box-shadow: 0 3px 14px rgba(0, 0, 0, 0.04);
}

.cards article p {
  color: #68756e;
  font-size: 14px;
}

.cards article h1 {
  overflow-wrap: anywhere;
  color: #073d2e;
}
.cards article h1.income {
  color: #087443;
}
.transaction-tools {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 12px;
  margin: 20px 0;
}

.transaction-tools input,
.transaction-tools select {
  padding: 13px;
  border: 1px solid #ddd;
  border-radius: 9px;
  background: white;
  font-size: 14px;
  outline: none;
}

.transaction-tools input:focus,
.transaction-tools select:focus {
  border-color: #16a36a;
  box-shadow: 0 0 0 3px rgba(22, 163, 106, 0.1);
}

@media (max-width: 600px) {
  .transaction-tools {
    grid-template-columns: 1fr;
  }
}
.welcome {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  margin-bottom: 25px;
  padding: 30px;
  background: linear-gradient(120deg, #073d2e, #008d58);
  color: white;
  border-radius: 18px;
  box-shadow: 0 6px 18px rgba(7, 61, 46, 0.15);
}

.welcome h1 {
  margin: 0 0 10px;
  font-size: 30px;
  font-weight: 700;
  letter-spacing: -0.5px;
}

.welcome p {
  margin: 0;
  color: #e0f3e9;
  font-size: 15px;
}

.welcome-date {
  font-size: 14px;
  color: white;
  text-align: right;
  background: rgba(255, 255, 255, 0.12);
  padding: 12px 16px;
  border-radius: 10px;
  font-weight: 500;
}

@media (max-width: 650px) {
  .welcome {
    align-items: flex-start;
    flex-direction: column;
    padding: 22px;
  }

  .welcome h1 {
    font-size: 25px;
  }

  .welcome-date {
    text-align: left;
  }
}



@media (max-width: 650px) {
  .welcome {
    align-items: flex-start;
    flex-direction: column;
  }

  .welcome-date {
    text-align: left;
  }
}
.summary-card {
  border: 1px solid #e8eee9;
  border-radius: 16px;
  padding: 22px;
  background: white;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.04);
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
  color: #68756e;
  font-size: 14px;
}

.card-icon {
  width: 42px;
  height: 42px;
  display: grid;
  place-items: center;
  border-radius: 10px;
  background: #e5f4ec;
  color: #087443;
  font-size: 22px;
  font-weight: bold;
}

.income-icon {
  background: #e5f4ec;
  color: #087443;
}

.expense-icon {
  background: #e5f4ec;
  color: #087443;
}

.budget-icon {
  background: #e5f4ec;
  color: #087443;
}

.summary-card h1 {
  margin: 20px 0 8px;
  font-size: 25px;
  overflow-wrap: anywhere;
}

.summary-card p {
  margin: 0;
  color: #849089;
  font-size: 13px;
}
.spending-card h3 {
  margin-top: 0;
  color: #073d2e;
}

.section-subtitle {
  color: #89958e;
  font-size: 13px;
  margin-bottom: 25px;
}

.category-item {
  margin-bottom: 22px;
}

.category-info {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 9px;
  font-size: 13px;
}

.category-info span {
  color: #58665e;
}

.category-info strong {
  color: #073d2e;
}

.progress-track {
  height: 9px;
  background: #edf2ef;
  border-radius: 20px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  border-radius: 20px;
}
.progress-fill.warning {
  background: #f59e0b;
}

.progress-fill.danger {
  background: #dc2626;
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
.food-progress {
  width: 65%;
  background: #008d58;
}

.rent-progress {
  width: 85%;
  background: #4b77d1;
}

.transport-progress {
  width: 45%;
  background: #e9a23b;
}

.utilities-progress {
  width: 30%;
  background: #9b72cf;
}
.comparison-card h3 {
  margin-top: 0;
  color: #073d2e;
}

.comparison-item {
  margin: 25px 0;
}

.comparison-label {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 10px;
  font-size: 13px;
}

.comparison-label span {
  color: #68756e;
}

.expense-text {
  color: #dc3545;
}

.comparison-track {
  height: 11px;
  background: #edf2ef;
  border-radius: 20px;
  overflow: hidden;
}

.comparison-income {
  width: 100%;
  height: 100%;
  background: #008d58;
  border-radius: 20px;
}

.comparison-expense {
  height: 100%;
  background: #e76b6b;
  border-radius: 20px;
}

.comparison-summary {
  display: flex;
  justify-content: space-between;
  border-top: 1px solid #edf0ed;
  padding-top: 18px;
  margin-top: 25px;
  font-size: 14px;
}

.comparison-summary strong {
  color: #087443;
}
.budget-card h3 {
  margin-top: 0;
  color: #073d2e;
}

.budget-item {
  margin-bottom: 23px;
}

.budget-info {
  display: flex;
  justify-content: space-between;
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

.budget-item small {
  display: block;
  margin-top: 7px;
  color: #89958e;
  font-size: 11px;
}
.progress-fill.over-budget {
  background: #dc3545;
}
.overlay form {
  max-height: calc(100vh - 30px);
  overflow-y: auto;
}
/* Save and Cancel buttons */
.form-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 10px;
}

.form-actions button {
  padding: 13px;
  border-radius: 9px;
  font-weight: 600;
  cursor: pointer;
  border: none;
}

.form-actions .save-button {
  background: #f5f5f5;
  color: #333;
  border: 1px solid #ddd;
}

.form-actions .save-button:active {
  background: #008d58;
  color: white;
  border: 2px solid #008d58;
}

.form-actions .cancel-button {
  background: #ffe2e2;
  color: #bd2525;
  border: 2px solid #dc3545;
}
.budget-progress {
  background: white;
  padding: 24px;
  border-radius: 16px;
  border: 1px solid #e8eeeb;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
  margin-top: 22px;
  margin-bottom: 25px;
}
.budget-edit {
  display: flex;
  align-items: center;
  gap: 12px;
}

.budget-edit strong {
  color: #008d58;
  font-size: 20px;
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

.progress-heading strong {
  color: #008d58;
  font-size: 22px;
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
.cards article h1.budget-safe {
  color: #087443;
}

.cards article h1.budget-caution {
  color: #e09a20;
}

.cards article h1.budget-danger {
  color: #dc3545;
}
.health-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  padding: 22px 24px;
  margin-bottom: 25px;
  background: white;
  border: 1px solid #e8eeeb;
  border-radius: 16px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
}

.health-card h3 {
  margin: 0 0 7px;
  color: #073d2e;
  font-size: 17px;
}

.health-card p {
  margin: 0;
  color: #718078;
  font-size: 13px;
}

.health-card strong {
  padding: 10px 16px;
  border-radius: 20px;
  font-size: 13px;
  white-space: nowrap;
}

.health-safe {
  background: #e5f4ec;
  color: #087443;
}

.health-warning {
  background: #fff4e5;
  color: #9a5b00;
}

.health-danger {
  background: #ffe8e8;
  color: #bd2525;
}

@media (max-width: 500px) {
  .health-card {
    align-items: flex-start;
    flex-direction: column;
  }
}

@media (max-width: 500px) {
  .transaction {
    gap: 8px;
    padding: 16px 8px;
    flex-wrap: wrap;
  }

  .transaction span {
    min-width: 120px;
  }

  .transaction small {
    font-size: 11px;
  }

  .transaction .delete {
    padding: 6px 9px;
  }
}

</style>