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
$service = mysql_real_escape_string($requestData['service']);
$val='';$mem_id=null;$is_available = '0';
$name = '';
$status = '0';
$end_date='';
$start_date='';
$extend_days=0;
if(!empty($email)){
	$mem = mysql_fetch_assoc(mysql_query("SELECT Name,id FROM register WHERE Email = '$email'"));
	$name = $mem['Name'];
	$mem_id=$mem['id'];
}
$srvc = mysql_fetch_assoc(mysql_query("SELECT * FROM ta_user_services WHERE mem_id = '$mem_id' AND service_type='$service'"));
if(!empty($srvc)){
	$status = $srvc['status'];
	$is_available=$srvc['id'];
	$end_date = $srvc['end_date'];
	$start_date = $srvc['start_date'];
	$extend_days = $srvc['extend_days'];
}
$val = "$mem_id#$name#$status#$start_date#$end_date#$extend_days#$is_available#$service";
echo $val;
?>