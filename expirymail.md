<?php
//include 'lib/DBConfig.php';
//$con=new DBConfig();
$con=mysql_connect('localhost','ta1','Buoyant.com');
mysql_select_db('buoyant',$con);
function getEmail($table, $condition){ // get email according to expiry date.
    $sql="Select Email FROM $table WHERE $condition";
    $res=  mysql_query($sql);
    $get=array();
while ($row = mysql_fetch_assoc($res)) {
  $get[]=$row['Email'];
}
return $get;
}
function formateMail($text){
   return $message = "
<html>
<head>
<meta http-equiv='Content-Type' content='text/html; charset=utf-8'>
<title>Untitled Document</title>
</head></head>
<body>

<table  width='55%' border='0' style='background-color: #f2f2f2;color: black;box-shadow: 2px 4px 15px rgb(0, 92, 138); border-radius:5px;    margin-left: 22%;' cellpadding='15' bgcolor='#005B8A' >

 <td align='center'><table border='0' cellpadding='0' cellspacing='0' width='600'>
 <tbody><tr>
 <td>
 <table  width='55%' border='0' cellpadding='0' cellspacing='0' width='100%'>
 <tbody><tr style='background-color=#f2f2f2;'> 
    <th  cellspacing='0' colspan='5' scope='col' bgcolor='#f2f2f2'>
	
	<img src='http://translatorsassociation.in/images/logo.png'  alt=''></th>
</tr>
 </tbody></table>
 </td>
 </tr>
 </tbody></table></td>
 </tr>
 <tr>
 <td align='center'><table border='0' cellpadding='0' cellspacing='0' width='600'>
 <tbody><tr>
 <td>
 <table border='0' cellpadding='0' cellspacing='0' width='100%'>
 <tbody><tr>
 <td style='color:#FFFFFF;background-color: #005B8A;text-align:center;font-size:14px;border-top:0px dashed #bbb;border-bottom:0px dashed #bbb;padding:10px 0'>
 <span>Online Business Portal - Language Translation &amp; Allied Services </span></td>
 </tr>
 <tr><td height='20'></td></tr>
 </tbody></table>
 <table bgcolor='#eee' width='100%'> <tbody><tr><td> 
 <table style='border-top: 5px solid #548097;
    margin: 0px auto;
    ' border='0' cellpadding='10' cellspacing='0' width='100%'>
<tbody><tr><th colspan='2' style='    text-transform: uppercase;
    color: #005B8A;
    text-align: center;
    border-bottom: 1px ridge rgba(0,0,0,0.1);'>Verification Mail</th></tr>
	
	
	<tr><th colspan='2' style='text-transform: uppercase;
    color: #005B8A;
    text-align: center;
    border-bottom: 1px ridge rgba(0,0,0,0.1); font-size: 11px;'>
       $text </th>
 
 
 </tr>
 
 <tr><td width='20'></td>
 <td style='font-size: 12px;

    font-family: serif;'> 
                </td>
 <td width='20'></td></tr>
 
 <tr>
 <td style='border-bottom: 2px solid #005B8A' width='50%'></td>
 
 <td style='border-bottom: 2px solid #005B8A' width='50%'></td>
 </tr></tbody></table>
 </td> </tr>
 </tbody></table>
 <table border='0' cellpadding='0' cellspacing='0'>
 <tbody><tr>
 <td height='30'></td>
 </tr>
 </tbody></table>
 <table style='border-top:0px dashed #bbb;border-bottom:0px dashed #bbb;padding:10px 0' border='0' cellpadding='0' cellspacing='0' width='100%'>
 <tbody><tr>
 <td width='30'></td>
 <td style='color:#005b8a;font-size:15px'>For any queries, please feel free to contact our Customer Care Executive :
 <a href='http://TranslatorsAssociation.in@gmail.com' target='_blank'>TranslatorsAssociation.in@<wbr>gmail.com</a></td>
 
 
 <td width='30'></td>
 
 </tr>
 </tbody></table>
 <table border='0' cellpadding='0' cellspacing='0'>
 <tbody><tr>
 <td height='10'></td>
 </tr>
 </tbody></table>
 <table border='0' cellpadding='0' cellspacing='0' width='100%'>
 <tbody><tr><td colspan='3' style='text-align:center;color:black;'>Get Social &amp; Promote your business with us@</td></tr>
 <tr><td colspan='3' height='20'></td></tr>
 <tr> <td width='230'></td>
 <td>
 <a href='https://www.facebook.com/TranslatorsAssociation.in' target='_blank'> <img src='https://ci4.googleusercontent.com/proxy/vs9scIJxWpb4s_iobpqJCOdvLukSHLigFIuSY87WFxrT1vzkOhr6ZAHRpIrp3WkYA66-exN9yj9AwmlvdAM3OaGH_cI=s0-d-e1-ft#http://translatorsassociation.in/assets/fb.png' class='CToWUd'></a>
 <a href='https://twitter.com/TransAsso' target='_blank'> <img src='https://ci3.googleusercontent.com/proxy/z5OHoLpUgcURepWJS2YkhxLqnvZeNQbwW8FDOwUHJJmi_1J-9VdRy01k1QsVixC9n9WtfFf4cwY5BXpsIYGiHcYbHRV1siLh=s0-d-e1-ft#http://translatorsassociation.in/assets/twiter.png' class='CToWUd'></a>
 <a href='https://plus.google.com/u/0/103186848938555534884/posts' target='_blank'> <img src='https://ci3.googleusercontent.com/proxy/KkGgjeU-P6MxYULbFNH9TqQtE3_mkn8v5R--cOUIv4VBsMFcQu9nNU9IQOTmGj22PjN9Idl6zMQ6ervqVWMXHjnM030=s0-d-e1-ft#http://translatorsassociation.in/assets/g+.png' class='CToWUd'></a>
 <a href='http://in.linkedin.com/pub/translators-association-in/a2/328/a57' target='_blank'> <img src='https://ci4.googleusercontent.com/proxy/lZfeb1KSVUnt_h4RhuDshmI-2mp8TyLMlinNLi8o1-yRd8EtsgQiaLSVxnPtZ3RP9xuhfItjE2o8NPfXDFBfnOhXQpw=s0-d-e1-ft#http://translatorsassociation.in/assets/in.png' class='CToWUd'></a> 
 </td><td width='180'></td>
 </tr>
 <tr> <td height='10'></td></tr>
 <tr> <td style='border-bottom:0px dashed #bbb' colspan='3'></td></tr>
 </tbody></table>
 
 <table border='0' cellpadding='0' cellspacing='0' width='100%'>
 <tbody><tr> <td height='10'></td></tr>
 <tr>
 <td width='30'></td>
 <td style='color:#005b8a;font-size:15px'>TranslatorsAssociation.in also Feature in* </td>
 <td width='30'></td></tr>
 <tr></tr>
 <tr><td>&nbsp;</td></tr>
 <tr><td width='20'></td>
 <td style='font-size: 12px;

    font-family: serif;color:black;'>Free &amp; Paid Packs | Premium Packs | Banners | Advertisement | Social-Business Promotions | 
Inter-Portal Advertisement | Database Access | Announcement Boards &amp; many more.</td>
 <td width='20'></td></tr>
 <tr><td colspan='3' height='20'></td></tr>
 <tr><td width='20'>&nbsp;</td><td colspan='2' style='color:black;'>Warm Regards,</td></tr>
 <tr><td width='20'>&nbsp;</td> <td colspan='2' style='color:black;'>TranslatorsAssociation.in</td></tr>
 </tbody></table>
 <table border='0' cellpadding='0' cellspacing='0'>
 <tbody><tr>
 <td height='10'></td>
 </tr>
 </tbody></table>
 </td>
 </tr>
 </tbody></table></td>
 </tr>
 <tr>
 <td align='center'><table border='0' cellpadding='0' cellspacing='0' width='600'>
 <tbody>
 <tr>
 <td align='left'><table border='0' cellpadding='8' cellspacing='0'>
 <tbody><tr>
 <td align='left' style='color:black;'> Copyright © TranslatorsAssociation.in </br>All Rights Reserved</td> 
 <!--<td width='100'></td>-->
 
 <td align='right' style='width: 60%;'>
 <a href='http://translatorsassociation.in/privacy_policy.php' style='color:blue;'>privacy policy</a> | 
 <a href='http://translatorsassociation.in/disclaimer.php' style='margin-left:15px;color:blue;'>Disclaimer</a> | 
 <a href='http://translatorsassociation.in/terms&amp;conditions.php' style='margin-left:25px;color:blue;'>Term Of Use</a></td>
 </tr>
 </tbody></table></td>
 
 </tr>
 </tbody></table></td>
 </tr>
 </tbody></table></td>
 </tr>
 
 
</tbody></table>
";
}
//Mail 3 day before expiry
$subject='Service Information';
$banner = getEmail('register', 'BannerEnd = curdate() + INTERVAL 3 DAY');
$gpackage = getEmail('register', 'PackageEnd = curdate() + INTERVAL 3 DAY');
$premium = getEmail('user_premium', 'EndDate = curdate() + INTERVAL 3 DAY');

$b_msg=  formateMail("Your Banner Service will expire in 3 days<br>Renew your services to continue.");
$gp_msg = formateMail("Your General Package will expire in 3 days<br>Renew your services to continue.");
$pr_msg = formateMail("Your premium package will expire in 3 days<br>Renew your services to continue.");

// Mail for expire services
$banner_end = getEmail('register', 'BannerEnd = curdate()');
$gpackage_end = getEmail('register', 'PackageEnd = curdate()');

$b_msgend =  formateMail("Your premium package is expired.<br/><a href='http://translatorsassociation.in/user-profile/profile/package-details.php'>Click here</a> to start your banner  service.");
$gp_msgend = formateMail("Your general package is expired.<br/><a href='http://translatorsassociation.in/user-profile/profile/package-details.php'>Click here</a> to start your package account.");
$pr_msgend = formateMail("Your premium package is expired.<br/><a href='http://translatorsassociation.in/user-profile/profile/package-details.php'>Click here</a> to start your premium package account.");
// warning for payment
$mwarning=getEmail('register', "Listing = 'Paid User' AND PaymentStatus = '0'");
foreach($mwarning as $mw){
	$sql="Select email FROM warning WHERE email='$mw'";
    $res=  mysql_fetch_assoc(mysql_query($sql));
	if($res['email'] == ''){
		mysql_query("INSERT INTO warning (id,email,date) VALUES ('','$mw',now())");
	}
	
}
// for testing
//mysql_query("INSERT INTO warning (id,email,date) VALUES ('','testing',now())");
$ewarn = getEmail('warning',"date = curdate() - INTERVAL 3 DAY");
$ewend = getEmail('warning',"date = curdate() - INTERVAL 6 DAY");
$ew_msgwr = formateMail("Dear Member, ​We have not received the payment yet for the selected Services. Please make the payment to Activate your services. Else your membership type will be auto-converted to FREE within 3-4 working days..<br/><a href='http://translatorsassociation.in/user-profile/profile/package-details.php'>Click here</a> to login your profile.");
$ew_msgend = formateMail("Your account is changed tp Free Membership.<br/><a href='http://translatorsassociation.in/user-profile/profile/package-details.php'>Click here</a> to login your profile.");
$headers  = 'MIME-Version: 1.0' . "\r\n";
$headers .= 'Content-type: text/html; charset=iso-8859-1' . "\r\n";
$headers .= 'From: info@translatorsassociations.com' . "\r\n";
if(!empty($banner)){
     foreach($banner as $b){
mail($b, $subject, $b_msg, $headers); //mail for banner.
}
}
if(!empty($gpackage)){
     foreach($gpackage as $gp){
mail($gp, $subject, $gp_msg, $headers); //for general package
}
}
if(!empty($premium)){
    foreach($premium as $p){
mail($p, $subject, $pr_msg, $headers); //for premium package.
}
}

if(!empty($banner_end)){
    foreach($banner_end as $be){
        mysql_query("UPDATE register SET BannerService = 0 WHERE Email='$be'");
        mail($be, $subject, $b_msgend, $headers); //mail for banner expire.  
    }

}
if(!empty($gpackage_end)){
    foreach($gpackage_end as $ge){
        mysql_query("UPDATE register SET PaymentStatus = 0 WHERE Email='$ge'");
mail($ge, $subject, $gp_msgend, $headers); //for general package expire
    }
}

// get id and email for Premium End
$pr_end=  mysql_query("SELECT Email, id FROM user_premium WHERE EndDate = curdate()");
while ($pe=  mysql_fetch_assoc($pr_end)){
        echo "<br>Pend{$pe['Email']}".$pe['id'];
        mysql_query("UPDATE user_premium SET PaymentStatus = 0, Status = 0 WHERE id='{$pe['id']}'");
mail($pe['Email'], $subject, $pr_msgend, $headers); //for premium package expire.
}

//mail for payment warning
if(!empty($ewarn)){
    foreach($ewarn as $e){
mail($e, $subject, $ew_msgwr, $headers); //for general package expire

    }
}
mail('shahnawazalam.790@gmail.com', $subject, $ew_msgwr, $headers);
//mail for membership change
if(!empty($ewend)){
    foreach($ewend as $e){
		 mysql_query("UPDATE register SET Listing = 'Free Listing' WHERE Email='$e'");
        mysql_query("DELETE FROM warning WHERE Email='$e'");
mail($e, $subject, $ew_msgend, $headers); //for general package expire
    }
}
// get id and email for Premium End
$pr_end=  mysql_query("SELECT Email, id FROM user_premium WHERE EndDate = curdate()");


// to delete premium package after 7 days of expiration.
mysql_query("DELETE FROM user_premium WHERE EndDate = curdate() - INTERVAL 7 DAY");

mysql_query("INSERT INTO action_log (action_name,status) VALUES ('Auto Job','SUCCESS')");
?>

