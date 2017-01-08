<?php
// Checking login
include '../../lib/DBConfig.php';
$con=new DBConfig();
ob_start();
session_start();
if(empty($_SESSION['UserA'])){
    //header("location: login.php");
    echo "<script>window.location='login.php';</script>";
    die();
}
//print_r($_REQUEST);
$id = $_REQUEST['id'];
$queryexport ="SELECT r.Email, r.id, r.Mobile, r.Name, h.date as date, h.comment, ac.name as action, (case when (h.actor = 0) then (select 'SYSTEM') else (select a.UserName from admin a where h.actor=a.id) end) as actor 
               FROM ta_member_history h INNER JOIN register r ON r.id=h.member_id 
			   LEFT JOIN ta_action ac ON h.action =  ac.id  WHERE r.id IN ($id) ";
$result = mysql_query($queryexport);
$header = "S No. \t Name \t Email \t Mobile \t Action \t Date \t Comment \t Actor";
$data='';
$cnt=1;
while ($row = mysql_fetch_assoc($result)) {
    $line = "$cnt \t {$row['Name']} \t {$row['Email']} \t {$row['Mobile']} \t {$row['action']} \t {$row['date']} \t {$row['comment']} \t {$row['actor']}";   
    $data .= trim($line) . "\n";
    $data = str_replace("\r", "", $data);
    
    if ($data == "") {
        $data = "\nno matching records found\n";
    }
    $cnt++;
}

header("Content-type: application/vnd.ms-excel; name='excel'");
header("Content-Disposition: attachment; filename=MemberHistory_".date('dmy').".xls");
header("Pragma: no-cache");
header("Expires: 0");
// output data
echo $header."\n".$data;
//echo $header;
?>