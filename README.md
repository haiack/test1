<?php

if (isset($_GET['Submit'])) {
    // Get input
    $target = $_REQUEST['ip'];

    // Determine OS and execute ping
    if (stristr(php_uname('s'), 'Windows NT')) {
        // Windows
        $cmd = shell_exec('ping ' . $target);
    } else {
        // *nix
        $cmd = shell_exec('ping -c 4 ' . $target);
    }

    // Display output
    echo '<pre>' . $cmd . '</pre>';
}

?>
