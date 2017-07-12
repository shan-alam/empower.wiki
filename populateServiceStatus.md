<?php
// Checking login
include '../../lib/DBConfig.php';
$con=new DBConfig();
ob_start();
session_start();
if(empty($_SESSION['UserA'])){
    header("location: ../login.php");
    die();
}
$actor=$_SESSION['UserA_id'];
// storing  request (ie, get/post) global array to a variable  
$requestData= $_REQUEST;
$email = mysql_real_escape_string($requestData['email']);
$val='';
if(!empty($email)){
	$mem = mysql_fetch_assoc(mysql_query("SELECT * FROM register WHERE Email = '$email'"));
	$val = "{$mem['id']}#{$mem['Name']}#{$mem['Listing']}#{$mem['PackageEnd']}#{$mem['PaymentStatus']}";
}
echo $val;
?>