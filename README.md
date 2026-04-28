
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>TMGM - Professional Trading Dashboard</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: #0B0E17;
            color: #E5E9F0;
            overflow-x: hidden;
        }

        /* Modern scroll */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #1E2433;
        }
        ::-webkit-scrollbar-thumb {
            background: #3B4A6B;
            border-radius: 10px;
        }

        /* App Container */
        .app-container {
            display: flex;
            min-height: 100vh;
            position: relative;
        }

        /* ========= POP-OUT MENU (SLIDING) ========= */
        .side-menu {
            position: fixed;
            top: 0;
            left: -280px;
            width: 280px;
            height: 100vh;
            background: rgba(18, 23, 34, 0.98);
            backdrop-filter: blur(12px);
            border-right: 1px solid rgba(73, 128, 255, 0.3);
            z-index: 1000;
            transition: left 0.35s cubic-bezier(0.2, 0.9, 0.4, 1.1);
            padding: 28px 20px;
            display: flex;
            flex-direction: column;
            gap: 32px;
            box-shadow: 8px 0 25px rgba(0,0,0,0.5);
        }

        .side-menu.open {
            left: 0;
        }

        .menu-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #2A3448;
            padding-bottom: 20px;
        }
        .menu-header h3 {
            font-weight: 700;
            background: linear-gradient(135deg, #FFF, #4F9EFF);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        .close-menu {
            background: none;
            border: none;
            color: #8E9BB0;
            font-size: 1.6rem;
            cursor: pointer;
            transition: 0.2s;
        }
        .close-menu:hover { color: #FF5E7C; transform: scale(1.1); }
        .menu-items {
            display: flex;
            flex-direction: column;
            gap: 22px;
        }
        .menu-item {
            display: flex;
            align-items: center;
            gap: 14px;
            padding: 12px 16px;
            border-radius: 16px;
            background: rgba(255,255,255,0.03);
            transition: 0.2s;
            cursor: pointer;
            font-weight: 500;
        }
        .menu-item i { width: 26px; font-size: 1.3rem; color: #3E7BFA; }
        .menu-item:hover {
            background: #2A3448;
            transform: translateX(6px);
        }

        /* Main content */
        .main-content {
            flex: 1;
            padding: 20px 28px 40px;
            transition: margin-left 0.3s;
            width: 100%;
        }

        /* Top Bar */
        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 32px;
        }
        .menu-toggle {
            background: #1E2538;
            border: none;
            color: white;
            font-size: 1.6rem;
            padding: 10px 16px;
            border-radius: 18px;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 2px 6px rgba(0,0,0,0.3);
        }
        .menu-toggle:hover { background: #2F3B5C; }
        .profile-badge {
            background: #10141F;
            padding: 8px 20px;
            border-radius: 40px;
            border: 1px solid #2B354B;
            font-weight: 600;
        }
        .profile-badge span { color: #FFD966; margin-right: 6px; }
        .account-size {
            background: linear-gradient(145deg, #1C263F, #0E121F);
            padding: 8px 18px;
            border-radius: 40px;
            font-weight: 700;
            font-size: 1rem;
        }
        .account-size i { margin-right: 8px; color: #30E0A1; }

        /* Dashboard Cards */
        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 24px;
            margin-bottom: 40px;
        }
        .card {
            background: #131A2C;
            border-radius: 28px;
            padding: 22px 20px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
            border: 1px solid rgba(72, 120, 255, 0.2);
            transition: 0.2s;
        }
        .card-title {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #8CA0C0;
            margin-bottom: 12px;
        }
        .card-value {
            font-size: 2rem;
            font-weight: 800;
            margin-bottom: 8px;
        }
        .success-message {
            background: #1C2F2A;
            border-left: 5px solid #2DCF7A;
            padding: 16px 20px;
            border-radius: 20px;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }
        .success-message i { font-size: 2rem; color: #2DCF7A; }
        .withdraw-section, .withdraw-form-area {
            background: #0F1422;
            border-radius: 32px;
            padding: 24px;
            margin-top: 20px;
        }
        .form-group {
            margin-bottom: 20px;
        }
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: #B9CAF0;
        }
        input, select {
            width: 100%;
            padding: 14px 18px;
            background: #1A2137;
            border: 1px solid #2F3A5C;
            border-radius: 24px;
            color: white;
            font-size: 1rem;
            transition: 0.2s;
        }
        input:focus, select:focus {
            outline: none;
            border-color: #3E7BFA;
            box-shadow: 0 0 0 3px rgba(62,123,250,0.3);
        }
        .currency-row {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }
        .currency-option {
            background: #20293F;
            border-radius: 40px;
            padding: 8px 20px;
            cursor: pointer;
            font-weight: 500;
            transition: 0.1s;
        }
        .selected-curr {
            background: #3E7BFA;
            color: white;
            box-shadow: 0 0 8px #3E7BFA;
        }
        .btn {
            background: #2F3B66;
            border: none;
            padding: 12px 24px;
            border-radius: 40px;
            font-weight: 700;
            color: white;
            cursor: pointer;
            transition: 0.2s;
            width: 100%;
            font-size: 1rem;
        }
        .btn-primary {
            background: linear-gradient(95deg, #2F6BFF, #9D4EFF);
            box-shadow: 0 4px 12px rgba(47,107,255,0.3);
        }
        .btn-primary:hover { opacity: 0.9; transform: scale(0.98); }
        .info-note {
            font-size: 0.75rem;
            color: #98A9C7;
            margin-top: 12px;
            text-align: center;
        }
        .processing-status {
            background: #262F44;
            border-radius: 28px;
            padding: 18px;
            margin-top: 20px;
            text-align: center;
        }
        .hidden {
            display: none;
        }
        hr {
            border-color: #262F44;
            margin: 20px 0;
        }
        .congrats-box {
            background: rgba(45,207,122,0.1);
            border-radius: 24px;
            padding: 12px 18px;
            font-weight: 500;
        }
        @media (max-width: 700px) {
            .main-content { padding: 16px; }
            .card-value { font-size: 1.6rem; }
        }
        .fake-loader {
            margin: 10px 0;
            font-size: 0.9rem;
            animation: pulse 1.2s infinite;
        }
        @keyframes pulse { 0% { opacity: 0.5; } 100% { opacity: 1; } }
    </style>
</head>
<body>
<div class="app-container">
    <!-- Pop-out side menu (now smooth animation) -->
    <div class="side-menu" id="sideMenu">
        <div class="menu-header">
            <h3><i class="fas fa-chart-line"></i> TMGM HUB</h3>
            <button class="close-menu" id="closeMenuBtn"><i class="fas fa-times"></i></button>
        </div>
        <div class="menu-items">
            <div class="menu-item" id="navDashboard">
                <i class="fas fa-tachometer-alt"></i> <span>Dashboard</span>
            </div>
            <div class="menu-item" id="navWithdraw">
                <i class="fas fa-hand-holding-usd"></i> <span>Withdrawal</span>
            </div>
            <div class="menu-item" id="navHistory">
                <i class="fas fa-clock"></i> <span>Transactions</span>
            </div>
            <div class="menu-item" id="navSupport">
                <i class="fas fa-headset"></i> <span>Support</span>
            </div>
        </div>
        <div style="margin-top: auto; font-size: 12px; text-align: center; padding-top: 20px; color:#5E7296;">
            <i class="fas fa-shield-alt"></i> Regulated Broker
        </div>
    </div>

    <div class="main-content">
        <div class="top-bar">
            <button class="menu-toggle" id="menuToggleBtn"><i class="fas fa-bars"></i> Menu</button>
            <div class="profile-badge"><i class="fas fa-user-circle"></i> Trader: <strong id="profileNameSpan">TMGM</strong> | ID: 8842</div>
            <div class="account-size"><i class="fas fa-chart-simple"></i> Account Size: <span id="accountSizeSpan">8,000</span> USD</div>
        </div>

        <!-- DASHBOARD SECTION (default visible) -->
        <div id="dashboardSection">
            <div class="success-message" id="congratsMsgContainer">
                <i class="fas fa-trophy"></i>
                <div><strong>🎉 CONGRATULATIONS, TMGM Trader! 🎉</strong><br>You have successfully executed 12 winning trades this month. Your disciplined strategy yields amazing results!</div>
            </div>
            <div class="dashboard-grid">
                <div class="card">
                    <div class="card-title"><i class="fas fa-wallet"></i> Available Balance</div>
                    <div class="card-value" id="balanceDisplay">$8,000.00</div>
                    <div style="font-size: 13px;">+24% this month</div>
                </div>
                <div class="card">
                    <div class="card-title"><i class="fas fa-chart-line"></i> Total Profit</div>
                    <div class="card-value" id="profitDisplay">+$1,245.60</div>
                    <div style="color:#2DCF7A;">↑ 8.2%</div>
                </div>
                <div class="card">
                    <div class="card-title"><i class="fas fa-star-of-life"></i> Win Rate</div>
                    <div class="card-value">87%</div>
                    <div>Excellent consistency</div>
                </div>
            </div>
            <div class="congrats-box">
                <i class="fas fa-chart-simple"></i> <strong>🏆 Trading milestone:</strong> 5 consecutive green days! Your risk management is exceptional. Keep climbing, champion!
            </div>
            <div style="margin-top: 20px; background: #0C1122; border-radius: 22px; padding: 18px; text-align: center;">
                <i class="fas fa-bell"></i> Latest: Withdrawal processing takes 2-3 business days. You can withdraw any currency!
            </div>
        </div>

        <!-- WITHDRAWAL PAGE (hidden initially) -->
        <div id="withdrawSection" style="display: none;">
            <h2><i class="fas fa-money-bill-wave"></i> Request Withdrawal</h2>
            <p style="margin-bottom: 20px;">Select your preferred payout currency & provide USDT address (for crypto payouts). Processing: 2-3 days.</p>
            <div class="withdraw-form-area">
                <div class="form-group">
                    <label>💰 Select Payout Currency</label>
                    <div class="currency-row" id="currencySelector">
                        <div class="currency-option selected-curr" data-curr="USD">🇺🇸 USD (US Dollar)</div>
                        <div class="currency-option" data-curr="EUR">🇪🇺 EUR (Euro)</div>
                        <div class="currency-option" data-curr="NGN">🇳🇬 NGN (Nigerian Naira)</div>
                        <div class="currency-option" data-curr="USDT">🪙 USDT (Tether ERC20/TRC20)</div>
                    </div>
                </div>
                <div class="form-group">
                    <label>🔹 USDT / Crypto Wallet Address (required for USDT/NGN stablecoin)</label>
                    <input type="text" id="usdtAddressInput" placeholder="0x... or T... or your wallet address" value="TMgmVaultWallet_0x3F7a">
                </div>
                <div class="form-group">
                    <label>💵 Withdrawal Amount (USD equivalent)</label>
                    <input type="number" id="withdrawAmount" placeholder="Enter amount in USD" min="10" step="10" value="500">
                </div>
                <div class="form-group">
                    <label>📝 Note: Withdrawal will be processed within 2-3 days after approval.</label>
                </div>
                <button class="btn btn-primary" id="requestWithdrawBtn"><i class="fas fa-paper-plane"></i> Request Withdrawal</button>
                <div class="info-note"><i class="fas fa-clock"></i> Withdrawal requests are final. Processing status will appear below.</div>
            </div>
            <!-- show processing status / success log -->
            <div id="withdrawalStatusArea" style="margin-top: 30px;"></div>
        </div>

        <!-- simple transaction history look-alike -->
        <div id="historySection" style="display: none;">
            <h3><i class="fas fa-history"></i> Recent Activity</h3>
            <ul style="list-style: none; margin-top: 20px;">
                <li style="background:#131A2C; border-radius: 20px; padding: 14px; margin-bottom: 12px;"><i class="fas fa-check-circle" style="color:#2DCF7A;"></i> Withdrawal $450 (USDT) - COMPLETED (3 days ago)</li>
                <li style="background:#131A2C; border-radius: 20px; padding: 14px; margin-bottom: 12px;"><i class="fas fa-arrow-up"></i> Deposit $2,000 - confirmed</li>
                <li style="background:#131A2C; border-radius: 20px; padding: 14px;"><i class="fas fa-chart-line"></i> Profit from ETH/USD +$340</li>
            </ul>
        </div>
        <div id="supportSection" style="display: none; text-align: center; padding: 40px;">
            <i class="fas fa-headset" style="font-size: 3rem;"></i>
            <p>24/7 Live support: support@tmgm.com | +1 (888) 770-1234</p>
        </div>
    </div>
</div>

<script>
    // ----------- GLOBAL STATE ------------
    let currentBalance = 8000;      // USD balance starts at 8,000
    let selectedCurrency = "USD";
    let profileName = "TMGM";        // fixed to TMGM as per request
    let accountSize = 8000;
    let pendingWithdrawal = null;     // store last withdrawal request
    
    // DOM elements
    const dashboardDiv = document.getElementById('dashboardSection');
    const withdrawDiv = document.getElementById('withdrawSection');
    const historyDiv = document.getElementById('historySection');
    const supportDiv = document.getElementById('supportSection');
    const balanceSpan = document.getElementById('balanceDisplay');
    const profitDisplaySpan = document.getElementById('profitDisplay');
    const profileSpan = document.getElementById('profileNameSpan');
    const accountSizeSpan = document.getElementById('accountSizeSpan');
    const currencyOptions = document.querySelectorAll('.currency-option');
    const usdtInput = document.getElementById('usdtAddressInput');
    const withdrawAmountInput = document.getElementById('withdrawAmount');
    const requestBtn = document.getElementById('requestWithdrawBtn');
    const withdrawalStatusDiv = document.getElementById('withdrawalStatusArea');
    const congratsContainer = document.getElementById('congratsMsgContainer');
    
    // menu toggles
    const sideMenu = document.getElementById('sideMenu');
    const menuToggleBtn = document.getElementById('menuToggleBtn');
    const closeMenuBtn = document.getElementById('closeMenuBtn');
    
    // update dashboard balance & profits
    function updateDashboardUI() {
        balanceSpan.innerText = `$${currentBalance.toFixed(2)}`;
        const profitValue = currentBalance - 8000; // dynamic profit from initial 8k
        if(profitValue >= 0) {
            profitDisplaySpan.innerHTML = `+$${profitValue.toFixed(2)}`;
            profitDisplaySpan.style.color = "#2DCF7A";
        } else {
            profitDisplaySpan.innerHTML = `-$${Math.abs(profitValue).toFixed(2)}`;
            profitDisplaySpan.style.color = "#FF7A5C";
        }
        accountSizeSpan.innerText = accountSize.toFixed(0);
        profileSpan.innerText = profileName; // always "TMGM"
    }
    
    // initial congrats message (showing some real congratulation texts)
    function refreshCongratsText() {
        const messages = [
            "🎉 CONGRATULATIONS, TMGM! 🎉 You've just achieved a 72% ROI this quarter! Master trader status unlocked!",
            "🏆 Amazing! Your disciplined trading increased your equity by $1,245 this month. Keep the momentum! 🚀",
            "✨ TMGM, you have been selected as 'Top Consistency Trader' – $200 bonus credited! ✨",
            "💎 Congratulations! Your withdrawal eligibility now enhanced. You're a PRO! 💎"
        ];
        const randomMsg = messages[Math.floor(Math.random() * messages.length)];
        congratsContainer.innerHTML = `<i class="fas fa-trophy"></i><div><strong>🎉 ${randomMsg}</strong><br>Balance reflects real profit growth. Keep crushing goals!</div>`;
    }
    
    // show withdrawal processing simulation (after request)
    function simulateWithdrawal(amount, currency, address) {
        // verify amount <= currentBalance
        if(amount <= 0) {
            withdrawalStatusDiv.innerHTML = `<div class="processing-status" style="background:#5A2E3A;"><i class="fas fa-exclamation-triangle"></i> Invalid amount! Please enter positive value.</div>`;
            return false;
        }
        if(amount > currentBalance) {
            withdrawalStatusDiv.innerHTML = `<div class="processing-status" style="background:#5A2E3A;"><i class="fas fa-ban"></i> Insufficient funds! Available: $${currentBalance.toFixed(2)}</div>`;
            return false;
        }
        if((currency === "USDT" || currency === "NGN") && (!address || address.trim() === "")) {
            withdrawalStatusDiv.innerHTML = `<div class="processing-status"><i class="fas fa-exclamation-circle"></i> Please provide a valid USDT / crypto address for ${currency} withdrawal.</div>`;
            return false;
        }
        // Show processing state:
        withdrawalStatusDiv.innerHTML = `
            <div class="processing-status">
                <i class="fas fa-spinner fa-pulse"></i> <strong>Processing withdrawal request...</strong><br>
                Amount: ${amount} USD → ${currency} <br>
                Wallet: ${currency === "USDT" || currency === "NGN" ? address.substring(0,12)+"..." : "Bank Transfer"} <br>
                ⏳ Status: Pending approval. Funds will be deducted after finalization.
                <div class="fake-loader"><i class="fas fa-clock"></i> Expected completion: 2-3 business days.</div>
            </div>
        `;
        // Simulate deduction after 2 seconds and show success + final completion after 2-3 days simulated (but for demonstration we show status "Will complete in 2-3d")
        setTimeout(() => {
            // actual deduction
            currentBalance -= amount;
            updateDashboardUI();
            // show "withdrawal completed simulation" but with message "Will be completed in 2-3 days"
            withdrawalStatusDiv.innerHTML = `
                <div class="processing-status" style="background: #12372E; border-left: 4px solid #2DCF7A;">
                    <i class="fas fa-check-circle" style="color:#2DCF7A;"></i> <strong>WITHDRAWAL INITIATED SUCCESSFULLY ✅</strong><br>
                    You requested ${amount} USD in ${currency}. Your funds have been reserved.<br>
                    <i class="fas fa-hourglass-half"></i> <strong>NOTE:</strong> Withdrawal will be fully completed and reflect in your external wallet within 2 to 3 days.<br>
                    <span style="font-size:13px;">🏦 USDT Address used: ${address.substring(0,15)}... | Transaction ID: TMG${Math.floor(Math.random()*100000)}</span><br>
                    <span style="color:#A0F0C0;">🎉 Congratulation TMGM! Your withdrawal request is successful. Broker has confirmed processing.</span>
                </div>
            `;
            // Also, extra congrats note in main dashboard? We can add a temporary alert-like effect.
            refreshCongratsText();
            // Additional update: after successful request, also reset any pending flag.
        }, 1800);
        return true;
    }
    
    // currency selection behavior
    function initCurrencySelect() {
        currencyOptions.forEach(opt => {
            opt.addEventListener('click', function() {
                currencyOptions.forEach(o => o.classList.remove('selected-curr'));
                this.classList.add('selected-curr');
                selectedCurrency = this.getAttribute('data-curr');
                // if currency selected is NGN or USDT we can remind about address
                if(selectedCurrency === "USDT") {
                    usdtInput.placeholder = "Required: Your USDT (TRC20/ERC20) address";
                } else if(selectedCurrency === "NGN") {
                    usdtInput.placeholder = "Required for NGN stablecoin: Your wallet address";
                } else {
                    usdtInput.placeholder = "Optional (only required for crypto/NGN)";
                }
            });
        });
    }
    
    // Request withdrawal handler
    function handleWithdrawRequest() {
        let amount = parseFloat(withdrawAmountInput.value);
        if(isNaN(amount)) amount = 0;
        let walletAddr = usdtInput.value.trim();
        if(selectedCurrency !== "USD" && selectedCurrency !== "EUR" && walletAddr === "" && (selectedCurrency === "USDT" || selectedCurrency === "NGN")) {
            withdrawalStatusDiv.innerHTML = `<div class="processing-status" style="background:#442a36;">⚠️ Please fill your ${selectedCurrency} wallet address.</div>`;
            return;
        }
        if(amount < 10) {
            withdrawalStatusDiv.innerHTML = `<div class="processing-status">⚠️ Minimum withdrawal is $10 USD.</div>`;
            return;
        }
        simulateWithdrawal(amount, selectedCurrency, walletAddr);
    }
    
    // Navigation + popout menu close/open perfect animation
    function setActiveSection(sectionId) {
        dashboardDiv.style.display = 'none';
        withdrawDiv.style.display = 'none';
        historyDiv.style.display = 'none';
        supportDiv.style.display = 'none';
        if(sectionId === 'dashboard') dashboardDiv.style.display = 'block';
        if(sectionId === 'withdraw') withdrawDiv.style.display = 'block';
        if(sectionId === 'history') historyDiv.style.display = 'block';
        if(sectionId === 'support') supportDiv.style.display = 'block';
        if(sectionId === 'withdraw' && withdrawalStatusDiv) {
            // Prefill any message not needed.
        }
        sideMenu.classList.remove('open'); // auto close after navigation for better UX
    }
    
    // Event listeners for menu items
    document.getElementById('navDashboard').addEventListener('click', () => setActiveSection('dashboard'));
    document.getElementById('navWithdraw').addEventListener('click', () => setActiveSection('withdraw'));
    document.getElementById('navHistory').addEventListener('click', () => setActiveSection('history'));
    document.getElementById('navSupport').addEventListener('click', () => setActiveSection('support'));
    
    menuToggleBtn.addEventListener('click', () => {
        sideMenu.classList.add('open');
    });
    closeMenuBtn.addEventListener('click', () => {
        sideMenu.classList.remove('open');
    });
    // Click outside to close? optional but great but we'll keep toggle
    document.addEventListener('click', function(event) {
        if(!sideMenu.contains(event.target) && !menuToggleBtn.contains(event.target) && sideMenu.classList.contains('open')) {
            sideMenu.classList.remove('open');
        }
    });
    
    // On load setup
    function init() {
        updateDashboardUI();
        refreshCongratsText();
        initCurrencySelect();
        requestBtn.addEventListener('click', handleWithdrawRequest);
        // set default selected currency USD;
        selectedCurrency = "USD";
        // After any withdrawal we also update dashboard
        setActiveSection('dashboard');
        // Make the profile name fixed to TMGM, account size fixed 8000 USD on UI everywhere
        profileSpan.innerText = "TMGM";
        accountSizeSpan.innerText = "8,000";
        // Additional visual: Show USDT address note default already present.
        // correct display of real congratulation
        const secondCongrats = document.querySelector('.congrats-box');
        if(secondCongrats) secondCongrats.innerHTML = `<i class="fas fa-chart-simple"></i> <strong>🏆 TMGM - Elite Performer:</strong> Your account surged +12% this week! You're eligible for premium withdrawal processing.`;
    }
    
    init();
</script>
</body>
</html>
