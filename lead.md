<?php
include '../lib/DBConfig.php';
$con=new DBConfig();
session_start();
// Creating session for post for reposting
$_SESSION['ar_post']=$_POST;
// getting all post data
if(isset($_POST['submit'])){
	$name = (isset($_POST['name'])) ? mysql_real_escape_string(trim($_POST['name'])) : '';
	$mobile = (isset($_POST['mobile'])) ? mysql_real_escape_string(trim($_POST['mobile'])) : '';
	$email = (isset($_POST['email'])) ? mysql_real_escape_string(trim($_POST['email'])) : '';
	$service = (isset($_POST['service'])) ? mysql_real_escape_string(trim($_POST['service'])) : '';
	$slanguage = (isset($_POST['slanguage'])) ? mysql_real_escape_string(trim($_POST['slanguage'])) : '';
	$tlanguage = (isset($_POST['tlanguage'])) ? mysql_real_escape_string(trim($_POST['tlanguage'])) : '';
	$country = (isset($_POST['country'])) ? mysql_real_escape_string(trim($_POST['country'])) : '';
	$state = (isset($_POST['state'])) ? mysql_real_escape_string(trim($_POST['state'])) : '';
	$location = (isset($_POST['location'])) ? mysql_real_escape_string(trim($_POST['location'])) : '';
	$message = (isset($_POST['message'])) ? mysql_real_escape_string(trim($_POST['message'])) : '';
	$area = (isset($_POST['range'])) ? mysql_real_escape_string(trim($_POST['range'])) : '';	
}else{
	echo "<script>alert('Please fill the form properly');window.location='post.php';</script>";die();
}
// validate server side

if($name == ''){ echo "<script>alert('Please enter your name');window.location='post.php';</script>";die();}
if($mobile == ''){ echo "<script>alert('Please enter your mobile number');window.location='post.php';</script>";die();}
if($email == ''){ echo "<script>alert('Please enter your email');window.location='post.php';</script>";die();}
if($service == ''){ echo "<script>alert('Please select a service');window.location='post.php';</script>";die();}
if($country == ''){ echo "<script>alert('Please select your county');window.location='post.php';</script>";die();}
if($state == ''){ echo "<script>alert('Please select your state');window.location='post.php';</script>";die();}
if($area == ''){ echo "<script>alert('Please select range');window.location='post.php';</script>";die();}
 
   $sr= mysql_query("SELECT * FROM services WHERE service = '$service'");
   $srvc= mysql_fetch_assoc($sr);
   $from=$srvc['from'];
   $target=$srvc['target'];
   
 if($slanguage == '' && $from == 2){ echo "<script>alert('Please select source language');window.location='post.php';</script>";die();}
 if($tlanguage == '' && $target == 2){ echo "<script>alert('Please target language');window.location='post.php';</script>";die();}

$msg="";

    /*----------------Logic start here--------------------------------------------*/
	
	$num = $con->sr_count("blocked_user WHERE email='$email' OR mobile='$mobile'","id");
	if($num > 0){ // Checking Whether user is bkocked.
		echo "<script>alert('You are not authorised to post here,please contact at TranslatorsAssociation.in@gmail.com');window.location='post.php';</script>";die();
	}
        if($area=='global'){
			$loc=""; // No area filter apply in Global condition.
			$lead = 50;
			$p_range = 30;
		}
		 if($area=='country'){
			$loc="AND Country = \"$country\"";
			$lead=25;
			$p_range = 15;
		}
         if($area=='state'){
			$loc="AND Country = \"$country\" AND State = \"$state\"";
			$lead = 13;
			$p_range = 6;
		}
	 
    function removeEnP($string) {
    // remove email
    $string = preg_replace('/([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)/','',$string);

    // remove phone
    //$string = preg_replace('/([0-9]+[\- ]?[0-9]+)/','',$string);
      $string = preg_replace('/([0-9]{2,}[\- ]?[0-9]{3,})/', '', $string);

    return $string;
}

function getLanguageP($slang, $tlang){ 
   //String for language selection for premium
   $lan_sel="";
   if($slang != ''){
       $lan_sel .= "AND Language LIKE '%$slang%'";
   }
   if($tlang != ''){
      $lan_sel .= " AND Language LIKE '%$tlang%'";
   }
   return $lan_sel;
}

function getLanguage($slang, $tlang){ 
   //String for language selection
   $lan_sel="";
   if($slang != ''){
       $lan_sel .= "AND Languages LIKE '%$slang%'";
   }
   if($tlang != ''){
      $lan_sel .= " AND Languages LIKE '%$tlang%'";
   }
   return $lan_sel;
}

function getPremium($state, $country, $service, $language, $p_type, $lim){
	$result=array();
      $query="SELECT Email FROM user_premium WHERE State = \"$state\" AND Country = \"$country\" AND Category = '$service' AND PremiumPackage = '$p_type' AND Status='1' $language ORDER BY ldate LIMIT $lim";
       $res=mysql_query($query);
       while($eml = mysql_fetch_assoc($res)){
		   $result[] = $eml['Email'];
	   }
       
       return $result;
   }
   
function getOtherLead($p_type, $location, $service, $lang, $slanguage, $tlanguage, $range){
    $email_lead = array();
    if($p_type=='Paid User'){
    $query="SELECT Email From register WHERE Listing = '$p_type' AND PaymentStatus=1 $lang AND status=1 AND ServicesCategory LIKE '%$service%' $location ORDER BY ldate LIMIT $range";
    }else{
    $query="SELECT Email From register WHERE Listing = '$p_type' $lang AND status=1 AND ServicesCategory LIKE '%$service%' $location ORDER BY ldate LIMIT $range";   
	}
    $get=mysql_query($query);
	$i=0;
    while($res=mysql_fetch_assoc($get)){
		$email_lead[$i] = $res['Email'];
		$i++;
    }
    return $email_lead;   
}
 
   // -------------------------------$query for premium package------------------------ 
   $lang_con=  getLanguageP($slanguage, $tlanguage);
   $p_email = array();
   $p_100 = array();
   $p_50 = array();
   $p_25 = array();
   $p_100 = getPremium($state, $country, $service, $lang_con, '100%',1);
   $c_100 = count($p_100);
   if($c_100 == 0){ //setting limit for 50%.
	   $lim_50 = 2;
   }else{
	   $lim_50 = 1;
   }
   $p_50 = getPremium($state, $country, $service, $lang_con, '50%', $lim_50);
   $c_50 = count($p_50);
   $flg25=0;
   $lim_25= 3 - ($c_50 + $c_100);
   $p_25 = getPremium($state, $country, $service, $lang_con, '25%', $lim_25);
   $p_email = array_merge($p_100, $p_50, $p_25);
   
   //Query ended for premium package.

   // -----------------------------Logic for others package----------------------------
   $lang_con=  getLanguage($slanguage, $tlanguage);
   $u_paid = array();
   $u_free = array();
   $p_range = $p_range + count($p_email);
   $u_paid = getOtherLead('Paid User', $loc, $service, $lang_con, $slanguage, $tlanguage, $p_range); // for paid user
   $f_range = $lead - (count($u_paid) + count($p_email));
   $u_free = getOtherLead('Free Listing', $loc, $service, $lang_con, $slanguage, $tlanguage, $f_range); // for free user
   $peml=implode("','",$p_email);//for premium user.
   $eml=implode("','",array_merge($u_paid,$u_free));// for non premium  
   $final_email = array_merge($p_email, $u_paid, $u_free);
   $ids=0;
   $idar=array();
   foreach($final_email as $fl){
	   $getid=mysql_query("SELECT id FROM register WHERE Email = '$fl'");
	   $gtid=mysql_fetch_assoc($getid);
	   $idar[$ids]=$gtid['id'];
	   $ids++;
   }
   $fid=implode(',', $idar);
   $final = implode(",", $final_email);
   // Inserting record into database
  
$message = removeEnP($message);
//echo count($final_email);
// print_r($final_email);die;

$query = "INSERT INTO post_project (FullName, MobileNo, EmailId, Country, State, Location, ServiceCategory, SourceLanguage, TargetLanguage, Message, PostDate, Status, IsLocal, AssignTo, AssignToID)"
          . " VALUES (\"$name\", \"$mobile\", \"$email\", \"$country\", \"$state\", \"$location\", '$service', \"$slanguage\", \"$tlanguage\", \"$message\", NOW(), '1', '$area', \"$final\", \"$fid\")";
 $done=mysql_query($query);
 if($done){
	 // updating lead for premium and non premium
  mysql_query("UPDATE user_premium SET NoOfLead = NoOfLead + 1, ldate=now() WHERE Email IN ('".$peml."')");
  mysql_query("UPDATE register SET NoOfLead = NoOfLead + 1, ldate=now() WHERE Email IN ('".$eml."')");

  // sending mail
  include 'post-mail.php';
 }
 
	
?>