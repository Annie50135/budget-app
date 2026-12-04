 <script lang="ts">
  let fullName = '';
  let email = '';
  let password = '';
  let confirmPassword = '';

  let showPassword = false;
  let showConfirmPassword = false;
  let errors: Record<string, string> = {};
  let successMessage = '';

  function validateForm() {
    const newErrors: Record<string, string> = {};

    if (!fullName.trim()) {
      newErrors.fullName = 'Full name is required.';
    } else if (fullName.trim().length < 2) {
      newErrors.fullName = 'Please enter your full name.';
    }

    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!email.trim()) {
      newErrors.email = 'Email address is required.';
    } else if (!emailPattern.test(email)) {
      newErrors.email = 'Please enter a valid email address.';
    }

    if (!password) {
      newErrors.password = 'Password is required.';
    } else if (password.length < 8) {
      newErrors.password = 'Password must be at least 8 characters.';
    }

    if (!confirmPassword) {
      newErrors.confirmPassword = 'Please confirm your password.';
    } else if (password !== confirmPassword) {
      newErrors.confirmPassword = 'Passwords do not match.';
    }

    errors = newErrors;
    return Object.keys(newErrors).length === 0;
  }

  function handleSubmit(event: SubmitEvent) {
    event.preventDefault();
    successMessage = '';

    if (validateForm()) {
      successMessage = `Account created for ${fullName}! Redirecting to login...`;
      fullName = '';
      email = '';
      password = '';
      confirmPassword = '';
    }
  }
</script>

<svelte:head>
  <title>PennyWise — Create Account</title>
</svelte:head>

<main class="page-wrapper">
  <div class="auth-card">
    <div class="brand">
      <div class="logo-badge">P</div>
      <span class="brand-name">PennyWise</span>
    </div>

    <div class="header-text">
      <h1>Create your account</h1>
      <p>Start managing your money in Naira</p>
    </div>

    {#if successMessage}
      <div class="success-banner">{successMessage}</div>
    {/if}

    <form on:submit={handleSubmit} novalidate>
      <div class="form-group">
        <label for="fullName">Full name</label>
        <input
          id="fullName"
          type="text"
          placeholder="Tunde Adebayo"
          bind:value={fullName}
          class:input-error={errors.fullName}
        />
        {#if errors.fullName}
          <span class="error-text">{errors.fullName}</span>
        {/if}
      </div>

      <div class="form-group">
        <label for="email">Email address</label>
        <input
          id="email"
          type="email"
          placeholder="tunde.adebayo@gmail.com"
          bind:value={email}
          class:input-error={errors.email}
        />
        {#if errors.email}
          <span class="error-text">{errors.email}</span>
        {/if}
      </div>

      <div class="form-group">
        <label for="password">Password</label>
        <div class="password-wrapper">
          <input
            id="password"
            type={showPassword ? 'text' : 'password'}
            placeholder="••••••••••••"
            bind:value={password}
            class:input-error={errors.password}
          />
          <button
            type="button"
            class="toggle-btn"
            on:click={() => (showPassword = !showPassword)}
          >
            {showPassword ? 'Hide' : 'Show'}
          </button>
        </div>
        {#if errors.password}
          <span class="error-text">{errors.password}</span>
        {/if}
      </div>

      <div class="form-group">
        <label for="confirmPassword">Confirm password</label>
        <div class="password-wrapper">
          <input
            id="confirmPassword"
            type={showConfirmPassword ? 'text' : 'password'}
            placeholder="••••••••••••"
            bind:value={confirmPassword}
            class:input-error={errors.confirmPassword}
          />
          <button
            type="button"
            class="toggle-btn"
            on:click={() => (showConfirmPassword = !showConfirmPassword)}
          >
            {showConfirmPassword ? 'Hide' : 'Show'}
          </button>
        </div>
        {#if errors.confirmPassword}
          <span class="error-text">{errors.confirmPassword}</span>
        {/if}
      </div>

      <button type="submit" class="submit-btn">Create account</button>
    </form>

    <p class="footer-link">
      Already have an account? <a href="/">Sign in</a>
    </p>
  </div>
</main>

<style>
  .page-wrapper {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #d6d6d2;
    padding: 1.5rem;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  }

  .auth-card {
    background-color: #f6f5f0;
    width: 100%;
    max-width: 420px;
    padding: 2.5rem 2rem;
    border-radius: 16px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
  }

  .brand {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.6rem;
    margin-bottom: 1.25rem;
  }

  .logo-badge {
    background-color: #5c735e;
    color: #ffffff;
    font-weight: 700;
    width: 30px;
    height: 30px;
    border-radius: 7px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1rem;
  }

  .brand-name {
    font-size: 1.25rem;
    font-weight: 700;
    color: #2c2c2a;
  }

  .header-text {
    text-align: center;
    margin-bottom: 1.75rem;
  }

  .header-text h1 {
    font-size: 1.5rem;
    font-weight: 700;
    color: #1f1f1e;
    margin: 0 0 0.35rem 0;
  }

  .header-text p {
    font-size: 0.9rem;
    color: #7a7a75;
    margin: 0;
  }

  .form-group {
    margin-bottom: 1.15rem;
    display: flex;
    flex-direction: column;
  }

  label {
    font-size: 0.85rem;
    font-weight: 600;
    color: #3a3a37;
    margin-bottom: 0.4rem;
  }

  input {
    width: 100%;
    padding: 0.75rem 0.9rem;
    border-radius: 8px;
    border: 1px solid transparent;
    background-color: #e6e5df;
    font-size: 0.95rem;
    color: #2c2c2a;
    box-sizing: border-box;
    outline: none;
    transition: border-color 0.2s, background-color 0.2s;
  }

  input:focus {
    background-color: #ffffff;
    border-color: #5c735e;
  }

  input.input-error {
    border-color: #c94a4a;
    background-color: #fdf6f6;
  }

  .password-wrapper {
    position: relative;
    display: flex;
    align-items: center;
  }

  .password-wrapper input {
    padding-right: 4rem;
  }

  .toggle-btn {
    position: absolute;
    right: 0.85rem;
    background: none;
    border: none;
    color: #5c5c57;
    font-size: 0.85rem;
    font-weight: 500;
    cursor: pointer;
  }

  .error-text {
    color: #c94a4a;
    font-size: 0.78rem;
    margin-top: 0.3rem;
  }

  .success-banner {
    background-color: #e3ede4;
    color: #2e5432;
    padding: 0.75rem;
    border-radius: 8px;
    font-size: 0.85rem;
    text-align: center;
    margin-bottom: 1.25rem;
    font-weight: 500;
  }

  .submit-btn {
    width: 100%;
    padding: 0.85rem;
    margin-top: 0.5rem;
    background-color: #5c735e;
    color: #ffffff;
    border: none;
    border-radius: 8px;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
    transition: background-color 0.2s;
  }

  .submit-btn:hover {
    background-color: #4b5f4d;
  }

  .footer-link {
    text-align: center;
    margin-top: 1.25rem;
    font-size: 0.85rem;
    color: #6e6e69;
  }

  .footer-link a {
    color: #5c735e;
    font-weight: 600;
    text-decoration: none;
  }

  .footer-link a:hover {
    text-decoration: underline;
  }
</style>          