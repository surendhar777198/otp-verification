# otp-verification
otp verification screen for any website to verify the reigister
!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OTP Verification</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:linear-gradient(135deg,#4f46e5,#7c3aed);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    width:360px;
    background:#fff;
    padding:35px;
    border-radius:15px;
    text-align:center;
    box-shadow:0 10px 25px rgba(0,0,0,.2);
}

h2{
    color:#333;
    margin-bottom:10px;
}

p{
    color:#666;
    font-size:14px;
    margin-bottom:25px;
}

.otp-box{
    display:flex;
    justify-content:space-between;
    margin-bottom:25px;
}

.otp-box input{
    width:48px;
    height:55px;
    border:2px solid #ddd;
    border-radius:10px;
    font-size:22px;
    text-align:center;
    outline:none;
    transition:.3s;
}

.otp-box input:focus{
    border-color:#4f46e5;
    box-shadow:0 0 8px rgba(79,70,229,.3);
}

button{
    width:100%;
    padding:14px;
    background:#4f46e5;
    color:#fff;
    border:none;
    border-radius:8px;
    font-size:16px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    background:#4338ca;
}

.resend{
    margin-top:20px;
    font-size:14px;
}

.resend a{
    color:#4f46e5;
    text-decoration:none;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">
    <h2>OTP Verification</h2>
    <p>Enter the 6-digit code sent to your mobile number.</p>

    <div class="otp-box">
        <input type="text" maxlength="1">
        <input type="text" maxlength="1">
        <input type="text" maxlength="1">
        <input type="text" maxlength="1">
        <input type="text" maxlength="1">
        <input type="text" maxlength="1">
    </div>

    <button onclick="verifyOTP()">Verify OTP</button>

    <div class="resend">
        Didn't receive the code?
        <a href="#">Resend OTP</a>
    </div>
</div>

<script>
const inputs = document.querySelectorAll(".otp-box input");

inputs.forEach((input, index) => {

    input.addEventListener("input", (e) => {
        e.target.value = e.target.value.replace(/[^0-9]/g, '');

        if (e.target.value && index < inputs.length - 1) {
            inputs[index + 1].focus();
        }
    });

    input.addEventListener("keydown", (e) => {
        if (e.key === "Backspace" && !input.value && index > 0) {
            inputs[index - 1].focus();
        }
    });

});

function verifyOTP() {
    let otp = "";

    inputs.forEach(input => {
        otp += input.value;
    });

    if (otp.length === 6) {
        alert("Entered OTP: " + otp);
        // Send OTP to server here
    } else {
        alert("Please enter the complete OTP.");
    }
}
</script>

</body>
</html>
