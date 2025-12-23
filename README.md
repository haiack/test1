<?php

if (isset($_GET['Submit'])) {
    // Retrieve user input
    $id = $_GET['id'];

    // Build vulnerable query
    $query = "SELECT first_name, last_name FROM users WHERE user_id = '$id';";

    // Execute query
    $result = mysqli_query($GLOBALS["___mysqli_ston"], $query) or die('<pre>' . ((is_object($GLOBALS["___mysqli_ston"])) ? mysqli_error($GLOBALS["___mysqli_ston"]) : (($___mysqli_res = mysqli_connect_error()) ? $___mysqli_res : false)) . '</pre>');

    // Display results
    while ($row = mysqli_fetch_assoc($result)) {
        echo "<pre>ID: {$row['user_id']}<br />First name: {$row['first_name']}<br />Surname: {$row['last_name']}</pre>";
    }
}

?>
