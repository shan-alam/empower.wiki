<?php
define("INC",$_SERVER['DOCUMENT_ROOT']);
require INC.'/sendgrid/vendor/autoload.php';
require INC.'/sendgrid/lib/SendGrid.php';
require INC.'/lib/DBConfig.php';
$con=new DBConfig();
$sendgrid = new SendGrid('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');
//$con=mysql_connect('localhost','ta1','Buoyant.com');
//mysql_select_db('buoyant',$con);
function getEmail($table, $condition,$colomn='Email'){ // get email according to expiry date.
    $sql="Select $colomn FROM $table WHERE $condition";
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
$banner = getEmail('ta_user_services', "service_type='Banner' AND end_date = curdate() + INTERVAL 3 DAY",'email');
$gpackage = getEmail('ta_user_services', "service_type='General' AND end_date = curdate() + INTERVAL 3 DAY",'email');
$premium = getEmail('ta_user_services', "service_type='Premium' AND end_date = curdate() + INTERVAL 3 DAY",'email');
$tender = getEmail('ta_user_services', "service_type='Tender' AND end_date = curdate() + INTERVAL 3 DAY",'email');

$b_msg=  formateMail("Your Banner Service will expire in 3 days<br>Renew your services to continue.");
$gp_msg = formateMail("Your General Package will expire in 3 days<br>Renew your services to continue.");
$pr_msg = formateMail("Your premium package will expire in 3 days<br>Renew your services to continue.");
$tr_msg = formateMail("Your tender package will expire in 3 days<br>Renew your services to continue.");

// Mail for expire services
$banner_end = getEmail('ta_user_services', "service_type='Banner' AND end_date = curdate()",'email');
$gpackage_end = getEmail('ta_user_services', "service_type='General' AND end_date = curdate()",'email');
$ppackage_end = getEmail('ta_user_services', "service_type='Premium' AND end_date = curdate()",'email');
$tpackage_end = getEmail('ta_user_services', "service_type='Tender' AND end_date = curdate()",'email');

$b_msgend =  formateMail("Your premium package is expired.<br/><a href='http://translatorsassociation.in/newProfile/getPackage.php'>Click here</a> to start your banner  service.");
$gp_msgend = formateMail("Your general package is expired.<br/><a href='http://translatorsassociation.in/newProfile/getPackage.php''>Click here</a> to start your package account.");
$pr_msgend = formateMail("Your premium package is expired.<br/><a href='http://translatorsassociation.in/newProfile/getPackage.php'>Click here</a> to start your premium package account.");
$tr_msgend = formateMail("Your tender package is expired.<br/><a href='http://translatorsassociation.in/newProfile/getPackage.php'>Click here</a> to start your tender package account.");


if(!empty($banner)){
     foreach($banner as $b){
	$emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($b)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($b_msg);
	$sendgrid->send($emails);
//mail($b, $subject, $b_msg, $headers); //mail for banner.
}
}
if(!empty($gpackage)){
     foreach($gpackage as $gp){
	 $emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($gp)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($gp_msg);
	$sendgrid->send($emails);
//mail($gp, $subject, $gp_msg, $headers); //for general package
}
}
if(!empty($premium)){
    foreach($premium as $p){
	$emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($p)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($pr_msg);
	$sendgrid->send($emails);
//mail($p, $subject, $pr_msg, $headers); //for premium package.
}
}
if(!empty($tender)){
    foreach($tender as $t){
	$emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($t)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($tr_msg);
	$sendgrid->send($emails);
//mail($t, $subject, $tr_msg, $headers); //for tender package.
}
}

if(!empty($banner_end)){
    foreach($banner_end as $be){
        mysql_query("UPDATE ta_user_services SET status = 0 WHERE email='$be' AND service_type='Banner'");
		$emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($be)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($b_msgend);
	$sendgrid->send($emails);
       // mail($be, $subject, $b_msgend, $headers); //mail for banner expire.  
    }

}
if(!empty($gpackage_end)){
    foreach($gpackage_end as $ge){
        mysql_query("UPDATE ta_user_services SET status = 0 WHERE email='$ge' AND service_type='General'");
		$emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($ge)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($gp_msgend);
	$sendgrid->send($emails);
//mail($ge, $subject, $gp_msgend, $headers); //for general package expire
    }
}
if(!empty($ppackage_end)){
    foreach($ppackage_end as $pe){
        mysql_query("UPDATE ta_user_services SET status = 0 WHERE email='$pe' AND service_type='Premium'");
		$emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($pe)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($pr_msgend);
	$sendgrid->send($emails);
//mail($ge, $subject, $pr_msgend, $headers); //for premium package expire
    }
}
if(!empty($tpackage_end)){
    foreach($tpackage_end as $te){
        mysql_query("UPDATE ta_user_services SET status = 0 WHERE email='$te' AND service_type='Tender'");
		$emails = new SendGrid\Email();  // multiple name will not display in to.
    $emails
			->addTo($te)
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($tr_msgend);
	$sendgrid->send($emails);
//mail($ge, $subject, $tr_msgend, $headers); //for tender package expire
    }
}

$emails = new SendGrid\Email();  // for testing.
    $emails
			->addTo('shahnawazalam.790@gmail.com')
			->setFrom('info@translatorsassociation.in')
			->setFromName('TranslatorsAssociation.in')
			->setSubject($subject)
			->setText('Confirmation')
			->setHtml($gp_msgend);
	$sendgrid->send($emails);

//mail('shahnawazalam.790@gmail.com', $subject, $ew_msgwr, $headers);


mysql_query("INSERT INTO action_log (action_name,status) VALUES ('Auto Job','SUCCESS')");
?>

