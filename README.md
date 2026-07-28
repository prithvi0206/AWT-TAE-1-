# AWT-TAE-1-
Write a program for student registration analysis using html, css , Javascript


<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>

    <style>
        body {
            font-family: Arial;
            background-color: #f2f2f2;
        }

        .container {
            width: 300px;
            margin: 50px auto;
            background: white;
            padding: 20px;
            border: 1px solid gray;
            border-radius: 5px;
        }

        h2 {
            text-align: center;
        }

        input {
            width: 100%;
            padding: 8px;
            margin-top: 5px;
            margin-bottom: 10px;
        }

        input[type="submit"] {
            background-color: blue;
            color: white;
            border: none;
            cursor: pointer;
        }

        input[type="submit"]:hover {
            background-color: darkblue;
        }
    </style>
</head>

<body>

<div class="container">

<h2>Registration Form</h2>

<form onsubmit="return validateForm()">

    <label>Name</label>
    <input type="text" id="name">

    <label>Mobile Number</label>
    <input type="text" id="mobile">

    <label>Email</label>
    <input type="text" id="email">

    <label>Password</label>
    <input type="password" id="password">

    <input type="submit" value="Register">

</form>

</div>

<script>

function validateForm()
{
    var name = document.getElementById("name").value;
    var mobile = document.getElementById("mobile").value;
    var email = document.getElementById("email").value;
    var password = document.getElementById("password").value;

    var mobilePattern = /^[0-9]{10}$/;
    var emailPattern = /^[^ ]+@[^ ]+\.[a-z]{2,3}$/;

    if(name == "")
    {
        alert("Enter your name");
        return false;
    }

    if(!mobile.match(mobilePattern))
    {
        alert("Enter valid 10-digit mobile number");
        return false;
    }

    if(!email.match(emailPattern))
    {
        alert("Enter valid email");
        return false;
    }

    if(password.length < 6)
    {
        alert("Password must be at least 6 characters");
        return false;
    }

    alert("Registration Successful");
    return true;
}

</script>

</body>
</html>