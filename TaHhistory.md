<?php
// Checking login
include '../../lib/DBConfig.php';
$con=new DBConfig();
ob_start();
session_start();
if(empty($_SESSION['UserA'])){
    //header("location: login.php");
    echo "<script>window.location='../login.php';</script>";
    die();
}
$tp=mysql_query("SELECT usertype FROM admin WHERE UserName='{$_SESSION['UserA']}' LIMIT 1");
$utp=mysql_fetch_assoc($tp);
$type = $utp['usertype'];
if($type==1){
$class= "class='edit_td'";
}else{
$class="";
}

// storing  request (ie, get/post) global array to a variable  
$requestData= $_REQUEST;
//print_r($requestData);die;
$columns = array( 
// datatable column index  => database column name
	0 =>'Name', 
	1 => 'Email',
	3 => 'Action',
	4 => 'Date',
	5 => 'Comment',
	6 => 'Actor'
);

// getting total number records without any search
$sql = "SELECT r.Email, r.id, r.Name, h.date as date, ac.name as action ";
$sql.="FROM ta_member_history h INNER JOIN register r ON r.id=h.member_id LEFT JOIN ta_action ac ON h.action =  ac.id ORDER BY h.id DESC"; // for terminated only
$query=mysql_query($sql) or die("employee-grid-data.php: get employees");
$totalData = mysql_num_rows($query);
$totalFiltered = $totalData;  // when there is no search parameter then total number rows = total number filtered rows.


$sql = "SELECT r.Email, r.id, r.Name, h.date as date, h.comment, ac.name as action, (case when (h.actor = 0) then (select 'SYSTEM') else (select a.UserName from admin a where h.actor=a.id) end) as actor ";
$sql.="FROM ta_member_history h INNER JOIN register r ON r.id=h.member_id LEFT JOIN ta_action ac ON h.action =  ac.id  WHERE 1=1 "; // for terminated only


// getting records as per search parameters

if( !empty($requestData['columns'][0]['search']['value']) ){   //name
	$sql.=" AND r.Name LIKE '".$requestData['columns'][0]['search']['value']."%' ";
}

if( !empty($requestData['columns'][1]['search']['value']) ){  
	$sql.=" AND r.Email LIKE '".$requestData['columns'][1]['search']['value']."%' ";
}
if( !empty($requestData['columns'][2]['search']['value']) ){  
	$sql.=" AND r.Mobile LIKE '".$requestData['columns'][2]['search']['value']."%' ";
}
if( !empty($requestData['columns'][3]['search']['value']) ){  
	$sql.=" AND r.Country LIKE '".$requestData['columns'][3]['search']['value']."%' ";
}
if( !empty($requestData['columns'][4]['search']['value']) ){  
	$sql.=" AND r.State LIKE '".$requestData['columns'][4]['search']['value']."%' ";
}
if( !empty($requestData['columns'][5]['search']['value']) ){  
    // exploding laguage
	$lang = explode(',',$requestData['columns'][5]['search']['value']);
	foreach($lang as $ln){
		$sql.=" AND r.Languages LIKE '%".$ln."%' ";
	}
	//$sql.=" AND Languages LIKE '%".$requestData['columns'][5]['search']['value']."%' ";
}


$query=mysql_query($sql) or die("employee-grid-data.php: get employees");
$totalFiltered = mysql_num_rows($query); // when there is a search parameter then we have to modify total number filtered rows as per search result.
	
//$sql.=" ORDER BY ". $columns[$requestData['order'][0]['column']]."   ".$requestData['order'][0]['dir']."   LIMIT ".$requestData['start']." ,".$requestData['length']."   ";  // adding length
$sql.=" ORDER BY h.id DESC  LIMIT ".$requestData['start']." ,".$requestData['length']."   ";  // adding length

$query=mysql_query($sql) or die("employee-grid-data.php: get employees");

	


$data = array();
$cnt = 1;
//$sn = $totalFiltered - $requestData['start'];
while( $row=mysql_fetch_array($query) ) {  // preparing an array
	$nestedData=array();
// counting lead
	$nestedData[] = $cnt ;
	$nestedData[] = $row["Name"];
    $nestedData[] = "<a id='{$row['id']}' class='distributedId' href='mailto:{$row['Email']}' style='color:black'>{$row['Email']}</a>"; // id use for report
	$nestedData[] = ucwords($row["action"]);
	$nestedData[] = date('d-m-Y',strtotime($row["date"]));
	$nestedData[] = $row["comment"];
	$nestedData[] = $row["actor"];
	$cnt++;
	$data[] = $nestedData;
}



$json_data = array(
			"draw"            => intval( $requestData['draw'] ),   // for every request/draw by clientside , they send a number as a parameter, when they recieve a response/data they first check the draw number, so we are sending same number in draw. 
			"recordsTotal"    => intval( $totalData ),  // total number of records
			"recordsFiltered" => intval( $totalFiltered ), // total number of records after searching, if there is no searching then totalFiltered = totalData
			"data"            => $data   // total data array
			);

echo json_encode($json_data);  // send data as json format

?>