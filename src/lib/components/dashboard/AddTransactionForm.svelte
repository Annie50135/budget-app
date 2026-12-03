
<script lang="ts">
  type Props = {
    newName: string;
    newAmount: string;
    newCategory: string;
    newType: string;
    onSubmit: (event: SubmitEvent) => void;
    onCancel: () => void;
  };

  let {
    newName = $bindable(),
    newAmount = $bindable(),
    newCategory = $bindable(),
    newType = $bindable(),
    onSubmit,
    onCancel
  }: Props = $props();
</script>

<div class="overlay">
  <form onsubmit={onSubmit}>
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
    <input
      bind:value={newName}
      placeholder="e.g. Food"
      required
    />

    <label>Amount (₦)</label>
    <input
      type="number"
      bind:value={newAmount}
      placeholder="Enter amount"
      min="1"
      required
    />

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
        onclick={onCancel}
      >
        Cancel
      </button>
    </div>
  </form>
</div>

<style>
  .overlay {
    position: fixed;
    inset: 0;
    background: #0008;
    display: grid;
    place-items: center;
    padding: 15px;
    z-index: 1000;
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

  h2 {
    margin-top: 0;
    color: #073d2e;
  }

  label {
    font-weight: 600;
    color: #34443d;
  }

  input,
  select {
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 7px;
    width: 100%;
    box-sizing: border-box;
  }

  input:focus,
  select:focus {
    outline: none;
    border-color: #008d58;
    box-shadow: 0 0 0 3px #008d5820;
  }

  .overlay form {
    max-height: calc(100vh - 30px);
    overflow-y: auto;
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
</style>
