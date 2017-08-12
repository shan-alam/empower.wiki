<?php
session_start();
extract($_POST);
$txnid=trim($_POST['txnid']);
$_SESSION['id']=trim($_POST['udf1']);
$status = 1;
//print_r($_POST);die;
include '../lib/DBConfig.php';
$con=new DBConfig();
$result = $con->findByQuery("SELECT * FROM register WHERE id = '{$_SESSION['id']}'");
$res = mysql_fetch_assoc($result);
$_SESSION['UserId'] = $res['Email'];
//$query = "INSERT INTO `ta_user_services(`mem_id`,`email`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`end_date`,`status`) VALUES";
		  
if($txnid != ''){
	$srvc = $con->fetch("ta_temp_transaction WHERE txn_id='$txnid' AND mem_id= '{$_SESSION['id']}'");
	while($srv=mysql_fetch_assoc($srvc)){
		$details[]=$srv['service_type'];
		$p_end = "NOW()+ INTERVAL 1 YEAR";
		if($srv['service_type']=='General' && $srv['duration']=='Quarterly'){
			$p_end = "NOW()+ INTERVAL 3 MONTH";
		}
		
		$check = mysql_fetch_array(mysql_query("SELECT id FROM ta_user_services WHERE mem_id='{$_SESSION['id']}' AND service_type='{$srv['service_type']}' AND category='{$srv['category']}' 
		AND language='{$category['language']}' AND country='{$srv['country']}' AND state='{$srv['state']}' AND sub_type='{$srv['sub_type']}'"));
		if(empty($check)){ // insert data
			$qr = "INSERT INTO `ta_user_services`
          (`mem_id`,`email`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`end_date`,`status`) VALUES
		  ('{$_SESSION['id']}','{$res['Email']}','{$srv['service_type']}','','{$srv['duration']}','{$srv['country']}','{$srv['state']}','{$srv['service']}','{$srv['language']}',NOW(),$p_end,'$status')";
			$done=mysql_query($query.$qr);
			//echo $qr;
		}else{
			$done=mysql_query("UPDATE ta_user_services SET start_date=now(),end_date=$p_end,status='$status',extend_days=0 WHERE mem_id='{$_SESSION['id']}' AND service_type='{$srv['service_type']}' AND category='{$srv['category']}' 
			AND language='{$srv['language']}' AND country='{$srv['country']}' AND state='{$srv['state']}' AND sub_type='{$srv['sub_type']}'");
		}
	}
}
$detail = implode(',',$details);
//echo $detail;die;
// deleting temp record from temp table and send mail
if($done){
	mysql_query("DELETE FROM `ta_temp_transaction` WHERE txn_id='$txnid'");
	$tvalue="VALUES ('','{$res['id']}','$txnid',\"$detail\",'$amount',now())";
	$con->insert('transaction',$tvalue);
			
	$tvalue="VALUES ('{$res['id']}','3','{$res['id']}',\"$detail\",now())";
	$con->insert('ta_member_history',$tvalue);
			
	include 'service_mail.php';
	echo "<script>
	window.location='../thanks.php?id=".$txnid."';
	</script>";
}
?>