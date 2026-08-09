:root {
    --bg-gradient: linear-gradient(135deg, #090514 0%, #110c26 100%);
    --phone-trim: linear-gradient(145deg, #7c3aed 0%, #4c1d95 50%, #1e1b4b 100%);
    --phone-inner-border: #9333ea;
    --screen-bg: #07040d;
    --gold: #a855f7; 
    --green: #10b981;
    --red: #f43f5e;
    --text-main: #ffffff;
    --text-muted: #6b7280;
    --border-glow: rgba(168, 85, 247, 0.25);
    --shake-intensity: 10px;
    --shake-speed: 0.35s;
}

body {
    margin: 0;
    padding: 20px 0;
    background: #090514;
    background-image: var(--bg-gradient);
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 90vh;
}

.app-container {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
}

.phone-frame {
    width: 290px;
    height: 520px;
    background: var(--phone-trim);
    border: 4px solid #1f1a3a;
    border-radius: 48px;
    padding: 10px;
    position: relative;
    box-shadow: 0 25px 60px -15px rgba(0, 0, 0, 0.8), 0 0 30px var(--border-glow);
}

.notch {
    width: 95px;
    height: 22px;
    background-color: #000000;
    position: absolute;
    top: 18px;
    left: 50%;
    transform: translateX(-50%);
    border-radius: 20px;
    z-index: 10;
}

.screen {
    width: 100%;
    height: 100%;
    background-color: var(--screen-bg);
    border: 2px solid var(--phone-inner-border);
    border-radius: 40px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    position: relative;
}

.icon-container {
    position: relative;
    margin-bottom: 15px;
    z-index: 2;
}

.lock-box {
    width: 65px;
    height: 65px;
    border: 2px solid #2e1065;
    border-radius: 20px;
    background: rgba(76, 29, 149, 0.15);
    display: flex;
    justify-content: center;
    align-items: center;
    transition: all 0.4s ease;
}

.lock-icon {
    width: 26px;
    height: 26px;
    fill: #a78bfa;
    transition: all 0.4s ease;
}

h2 {
    color: var(--text-main);
    font-size: 1.2rem;
    margin: 0 0 6px 0;
    font-weight: 600;
    z-index: 2;
}

.subtitle {
    color: var(--text-muted);
    font-size: 0.75rem;
    margin: 0 0 20px 0;
    text-align: center;
    max-width: 85%;
    z-index: 2;
}

.otp-container {
    display: flex;
    gap: 6px;
    margin-bottom: 20px;
    z-index: 2;
}

.otp-input {
    width: 32px;
    height: 42px;
    background-color: #120924;
    border: 2px solid #3b0764;
    border-radius: 8px;
    text-align: center;
    font-size: 1.2rem;
    font-weight: 700;
    color: var(--text-main);
    outline: none;
    transition: all 0.2s ease;
}

.otp-input:focus {
    border-color: var(--gold);
    background-color: #07040d;
    box-shadow: 0 0 10px rgba(168, 85, 247, 0.4);
}

.verify-btn {
    width: 82%;
    padding: 12px;
    background-color: var(--gold);
    color: #ffffff;
    border: none;
    border-radius: 12px;
    font-weight: 700;
    font-size: 0.85rem;
    box-shadow: 0 4px 14px rgba(168, 85, 247, 0.3);
    z-index: 2;
}

.timer-container {
    margin-top: 15px;
    font-size: 0.75rem;
    color: var(--text-muted);
    z-index: 2;
}

.status-text {
    color: var(--text-muted);
    font-size: 0.75rem;
    margin-top: 15px;
    opacity: 0;
    z-index: 2;
    transition: all 0.4s ease;
}

.shake-error {
    animation: shake var(--shake-speed) ease-in-out;
}

@keyframes shake {
    0%, 100% { transform: translateX(0); }
    15%, 45%, 75% { transform: translateX(calc(-1 * var(--shake-intensity))); }
    30%, 60%, 90% { transform: translateX(var(--shake-intensity)); }
}

.screen.error .otp-input { border-color: var(--red); color: var(--red); }
.screen.error .lock-box { border-color: var(--red); background: rgba(244, 63, 94, 0.1); }
.screen.error .lock-icon { fill: var(--red); transform: rotate(-15deg); }

.screen.success .lock-box { border-color: var(--green); background: rgba(16, 185, 129, 0.1); }
.screen.success .lock-icon { fill: var(--green); }
.screen.success .verify-btn { background-color: var(--green); color: white; }
.screen.success .otp-input { border-color: var(--green); color: var(--green); }
.screen.success .status-text { opacity: 1; color: var(--green); }
