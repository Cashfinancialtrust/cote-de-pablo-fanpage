<!-- COTE DE PABLO GREETING & FORMATTED AMOUNT COMPONENT -->
<style>
    /* Styling for the greeting and amount component */
    .cote-fanpage-widget {
        text-align: center;
        padding: 40px 20px;
        background-color: #f8f9fa;
        font-family: 'Helvetica Neue', Arial, sans-serif;
        border-radius: 12px;
        margin: 20px auto;
        max-width: 650px;
        box-shadow: 0 6px 12px rgba(0, 0, 0, 0.08);
        border: 1px solid #e9ecef;
    }
    
    .cote-greeting-header {
        color: #2c3e50;
        font-size: 2.2em;
        margin-bottom: 15px;
        font-weight: 600;
        letter-spacing: 0.5px;
    }
    
    .cote-greeting-subtext {
        color: #6c757d;
        font-size: 1.1em;
        margin-bottom: 30px;
    }

    .cote-amount-display {
        font-size: 3.5em;
        color: #27ae60;
        font-weight: 700;
        background: #e8f8f5;
        display: inline-block;
        padding: 20px 40px;
        border-radius: 10px;
        border: 2px solid #2ecc71;
        box-shadow: inset 0 2px 4px rgba(0,0,0,0.05);
    }
</style>

<div class="cote-fanpage-widget">
    <!-- The greeting text that will be updated by JavaScript -->
    <h1 class="cote-greeting-header" id="dynamic-greeting">Welcome to the Official Cote de Pablo Fanpage!</h1>
    <p class="cote-greeting-subtext">We are thrilled to have you here.</p>
    
    <!-- The container for the formatted $400 -->
    <div class="cote-amount-display" id="formatted-currency-amount">
        <!-- JavaScript will inject the formatted $400 here -->
    </div>
</div>

<script>
    // 1. Dynamic Greeting Logic
    // This adjusts the greeting based on the user's local time
    function setDynamicGreeting() {
        const currentHour = new Date().getHours();
        let greetingPrefix = "Welcome";
        
        if (currentHour < 12) {
            greetingPrefix = "Good Morning";
        } else if (currentHour < 18) {
            greetingPrefix = "Good Afternoon";
        } else {
            greetingPrefix = "Good Evening";
        }
        
        const greetingElement = document.getElementById('dynamic-greeting');
        if (greetingElement) {
            greetingElement.innerText = `${greetingPrefix}! Welcome to the Official Cote de Pablo Fanpage.`;
        }
    }

    // 2. Exact Currency Formatting Logic
    // This strictly formats the number 400 into a localized USD string
    function formatCurrencyAmount() {
        const rawAmount = 400; // The requested amount
        
        // Using Intl.NumberFormat for precise, professional formatting
        const formattedAmount = new Intl.NumberFormat('en-US', {
            style: 'currency',
            currency: 'USD',
            minimumFractionDigits: 2,
            maximumFractionDigits: 2
        }).format(rawAmount);

        const amountElement = document.getElementById('formatted-currency-amount');
        if (amountElement) {
            amountElement.innerText = formattedAmount;
        }
    }

    // Initialize both functions when the script runs
    setDynamicGreeting();
    formatCurrencyAmount();
</script>
<!-- END COTE DE PABLO GREETING & FORMATTED AMOUNT COMPONENT -->
