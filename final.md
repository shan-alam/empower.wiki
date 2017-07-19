<?php
session_start();
$escapedGet = array_map('mysql_real_escape_string', $_POST);
extract($escapedGet);
$_SESSION['UserId']=$udf8;
$_SESSION['id']=$udf7;
$status = '1';
//print_r($_POST);
include '../lib/DBConfig.php';
$con=new DBConfig();
$result = $con->findByQuery("SELECT * FROM register WHERE id = '{$_SESSION['id']}'");
$res = mysql_fetch_assoc($result);
$query = "INSERT INTO `ta_user_services`
          (`mem_id`,`email`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`end_date`,`status`) VALUES";
$detail="";
if(isset($_POST['udf6'])){  // Renew premium package.
if($_POST['udf6'] !=''){
    $sql="UPDATE user_premium SET ActivationDate=NOW(), EndDate= NOW() + INTERVAL 1 YEAR, Status=1, PaymentStatus=1 WHERE id = '$udf6'";
	mysql_query($sql);
	$detail.="Renew Premium Package | ";
}
}
// premium package
if(isset($_POST['udf4'])){
	if($_POST['udf4']=='premium'){
	$pre=$con->fetch("temp_premium WHERE user_id='{$res['Email']}' AND date=now() LIMIT 1");
	$pr=mysql_fetch_assoc($pre);
    $sql = "INSERT INTO user_premium (Email, UserId, PremiumPackage, Country, State, Category, Language, Price, Status, ActivationDate, EndDate, PaymentStatus)"
            . " VALUES('{$_SESSION['UserId']}', '{$res['id']}', '{$pr['type']}', '{$pr['country']}', '{$pr['state']}', '{$pr['service']}', '{$pr['language']}', $amount, '1', NOW(), NOW() + INTERVAL 1 YEAR, '1')";
	mysql_query($sql);
	$con->del('temp_premium','user_id',$_SESSION['UserId']);
	$detail.="Premium Package | ";
	
	$check = mysql_fetch_array(mysql_query("SELECT id FROM ta_user_services WHERE mem_id='{$_SESSION['id']}' AND service_type='Premium' AND category='{$pr['service']}' 
	AND language='{$pr['language']}' AND country='{$pr['country']}' AND state='{$pr['state']}' AND sub_type='{$pr['type']}'"));
	if(empty($check)){ // insert data
	$qr = "('{$_SESSION['id']}','{$res['Email']}','Premium','','Yearly','{$pr['country']}','{$pr['state']}','{$pr['service']}','{$pr['language']}',NOW(),NOW() + INTERVAL 1 YEAR,'$status')";
	mysql_query($query.$qr);
	}else{
	mysql_query("UPDATE ta_user_services SET start_date=now(),end_date=NOW() + INTERVAL 1 YEAR,status='$status' WHERE mem_id='{$_SESSION['id']}' AND service_type='Premium' AND category='{$pr['service']}' 
	AND language='{$pr['language']}' AND country='{$pr['country']}' AND state='{$pr['state']}' AND sub_type='{$pr['type']}'");
	}
	
	}
}
// combo package
if(isset($_POST['udf1'])){
	if(isset($_POST['udf1'])=='combo'){
if($_POST['udf5']=='Yearly'){
    $p_end = "NOW()+ INTERVAL 1 YEAR";
}else{
    $p_end = "NOW()+ INTERVAL 3 MONTH";
}
    $sql="UPDATE register SET PaymentStatus=1, PackageEnd = $p_end WHERE id='{$res['id']}'";
    mysql_query($sql);
	$detail.="Combo Package | ";
	
	$check = mysql_fetch_array(mysql_query("SELECT id FROM ta_user_services WHERE mem_id='{$_SESSION['id']}' AND service_type='General'"));
	if(empty($check)){ // insert data
	  $qr = "('{$_SESSION['id']}','{$res['Email']}','General','','{$_POST['udf5']}','','','','',NOW(),$p_end,'$status')";
	  mysql_query($query.$qr);
	}else{
	  mysql_query("UPDATE ta_user_services SET start_date=now(),end_date=$p_end,status='$status' WHERE mem_id='{$_SESSION['id']}' AND service_type='General'");
	}
}
}
// Banner
if(isset($_POST['udf2'])){
	if($_POST['udf2']=='banner'){
		$sql="UPDATE register SET BannerService=1, BannerEnd = NOW() + INTERVAL 1 YEAR WHERE id='{$res['id']}'";
		mysql_query($sql);
		$detail.="Banner Service | ";
		
		$check = mysql_fetch_array(mysql_query("SELECT id FROM ta_user_services WHERE mem_id='{$_SESSION['id']}' AND service_type='Banner'"));
		if(empty($check)){ // insert data
		  $qr = "('{$_SESSION['id']}','{$res['Email']}','Banner','','Yearly','','','','',NOW(),NOW() + INTERVAL 1 YEAR,'$status')";
		  mysql_query($query.$qr);
		}else{
		  mysql_query("UPDATE ta_user_services SET start_date=now(),end_date=NOW() + INTERVAL 1 YEAR,status='$status' WHERE mem_id='{$_SESSION['id']}' AND service_type='Banner'");
		}
	}
}
// tender
if(isset($_POST['udf3'])){
	if($_POST['udf3']=='tender'){
		$value="VALUES ('', '{$res['id']}', 'start', NOW(), NOW() + INTERVAL 1 YEAR, '1')";
		$con->insert('user_tender',$value);
		$detail.="Tender Service | ";
		
		$check = mysql_fetch_array(mysql_query("SELECT id FROM ta_user_services WHERE mem_id='{$_SESSION['id']}' AND service_type='Tender'"));
		if(empty($check)){ // insert data
		  $qr = "('{$_SESSION['id']}','{$res['Email']}','Tender','','Yearly','','','','',NOW(),NOW() + INTERVAL 1 YEAR,'$status')";
		  mysql_query($query.$qr);
		}else{
		  mysql_query("UPDATE ta_user_services SET start_date=now(),end_date=NOW() + INTERVAL 1 YEAR,status='$status' WHERE mem_id='{$_SESSION['id']}' AND service_type='Tender'");
		}
	}
}

if($txnid != ''){
	$tvalue="VALUES ('','{$res['id']}','$txnid',\"$detail\",'$amount',now())";
		$con->insert('transaction',$tvalue);
		
	$tvalue="VALUES ('{$res['id']}','3','{$res['id']}',\"$detail\",now())";
		$con->insert('ta_member_history',$tvalue);
		
		include 'service_mail.php';
}         

echo "<script>
window.location='../thanks.php?id=".$txnid."';
</script>";
?>
