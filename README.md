<?php

if (isset($_POST['Change'])) {
    // Very weak session ID generation - just incrementing a number!
    $cookie_value = $_COOKIE['dvwaSession'] ?? 0;
    $cookie_value++;
    setcookie('dvwaSession', $cookie_value, time() + 3600, '/');
}

?>
<html>
<head>
    <title>Weak Session IDs - Low</title>
</head>
<body>
    <h1>Weak Session IDs (Low)</h1>
    <p>Current session cookie value: <?php echo $_COOKIE['dvwaSession'] ?? 'None'; ?></p>
    <form method="post">
        <input type="submit" name="Change" value="Generate New Session ID">
    </form>
</body>
</html>
