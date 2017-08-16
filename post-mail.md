<?
//error_reporting(E_ALL);
define("INC",$_SERVER['DOCUMENT_ROOT'].'/sendgrid/');
require INC.'vendor/autoload.php';
require INC.'lib/SendGrid.php';
$sendgrid = new SendGrid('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');

$subject = 'Inquiry for you';
// message
$headers  = 'MIME-Version: 1.0' . "\r\n";
$headers .= 'Content-type: text/html; charset=iso-8859-1' . "\r\n";
$headers .= 'From: TranslatorsAssociation.in<info@translatorsassociation.in>' . "\r\n";
date_default_timezone_set("Asia/Kolkata");
$date=date("d:m:Y h:i:sa");
$message1 = "<html>
<head>
<meta name='viewport' content='width=device-width' />

<meta http-equiv='Content-Type' content='text/html; charset=UTF-8' />
<title>TranslatorsAssociation.in</title>
<style>
* { 
	margin:0;
	padding:0;
}
* { font-family: 'Helvetica Neue', 'Helvetica', Helvetica, Arial, sans-serif; }

img { 
	max-width: 100%; 
}
.collapse {
	margin:0;
	padding:0;
}
body {
	-webkit-font-smoothing:antialiased; 
	-webkit-text-size-adjust:none; 
	width: 100%!important; 
	height: 100%;
}


/* ------------------------------------- 
		ELEMENTS 
------------------------------------- */
a { color: #2BA6CB;}

.btn {
	text-decoration:none;
	color: #FFF;
	background-color: #666;
	padding:10px 16px;
	font-weight:bold;
	margin-right:10px;
	text-align:center;
	cursor:pointer;
	display: inline-block;
}

p.callout {
	padding:15px;
	background-color:#ECF8FF;
	margin-bottom: 15px;
}
.callout a {
	font-weight:bold;
	color: #2BA6CB;
}

table.social {
/* 	padding:15px; */
	background-color: #ebebeb;
	
}
.social .soc-btn {
	padding: 3px 7px;
	font-size:12px;
	margin-bottom:10px;
	text-decoration:none;
	color: #FFF;font-weight:bold;
	display:block;
	text-align:center;
}
a.fb { background-color: #3B5998!important; }
a.tw { background-color: #1daced!important; }
a.gp { background-color: #DB4A39!important; }
a.ms { background-color: #000!important; }

.sidebar .soc-btn { 
	display:block;
	width:100%;
}

/* ------------------------------------- 
		HEADER 
------------------------------------- */
table.head-wrap { width: 100%;}

.header.container table td.logo { padding: 15px; }
.header.container table td.label { padding: 15px; padding-left:0px;}


/* ------------------------------------- 
		BODY 
------------------------------------- */
table.body-wrap { width: 100%;}


/* ------------------------------------- 
		FOOTER 
------------------------------------- */
table.footer-wrap { width: 100%;	clear:both!important;
}
.footer-wrap .container td.content  p { border-top: 1px solid rgb(215,215,215); padding-top:15px;}
.footer-wrap .container td.content p {
	font-size:10px;
	font-weight: bold;
	
}


/* ------------------------------------- 
		TYPOGRAPHY 
------------------------------------- */
h1,h2,h3,h4,h5,h6 {
font-family: 'HelveticaNeue-Light', 'Helvetica Neue Light', 'Helvetica Neue', Helvetica, Arial, 'Lucida Grande', sans-serif; line-height: 1.1; margin-bottom:15px; color:#000;
}
h1 small, h2 small, h3 small, h4 small, h5 small, h6 small { font-size: 60%; color: #6f6f6f; line-height: 0; text-transform: none; }

h1 { font-weight:200; font-size: 44px;}
h2 { font-weight:200; font-size: 37px;}
h3 { font-weight:500; font-size: 27px;}
h4 { font-weight:500; font-size: 23px;}
h5 { font-weight:900; font-size: 17px;}
h6 { font-weight:900; font-size: 14px; text-transform: uppercase; color:#444;}

.collapse { margin:0!important;}

p, ul { 
	margin-bottom: 10px; 
	font-weight: normal; 
	font-size:14px; 
	line-height:1.6;
}
p.last { margin-bottom:0px;}

ul li {
	margin-left:5px;
	list-style-position: inside;
}

/* ------------------------------------- 
		SIDEBAR 
------------------------------------- */
ul.sidebar {
	background:#ebebeb;
	display:block;
	list-style-type: none;
}
ul.sidebar li { display: block; margin:0;}
ul.sidebar li a {
	text-decoration:none;
	color: #666;
	padding:10px 16px;
/* 	font-weight:bold; */
	margin-right:10px;
/* 	text-align:center; */
	cursor:pointer;
	border-bottom: 1px solid #777777;
	border-top: 1px solid #FFFFFF;
	display:block;
	margin:0;
}
ul.sidebar li a.last { border-bottom-width:0px;}
ul.sidebar li a h1,ul.sidebar li a h2,ul.sidebar li a h3,ul.sidebar li a h4,ul.sidebar li a h5,ul.sidebar li a h6,ul.sidebar li a p { margin-bottom:0!important;}



/* --------------------------------------------------- 
		RESPONSIVENESS
		Nuke it from orbit. It's the only way to be sure. 
------------------------------------------------------ */

/* Set a max-width, and make it display as block so it will automatically stretch to that width, but will also shrink down on a phone or something */
.container {
	display:block!important;
	max-width:640px!important;
	margin:0 auto!important; /* makes it centered */
	clear:both!important;
}

/* This should also be a block element, so that it will fill 100% of the .container */
.content {
	padding:15px;
	max-width:640px;
	margin:0 auto;
	display:block; 
}

/* Let's make sure tables in the content area are 100% wide */
.content table { width: 100%; }


/* Odds and ends */
.column {
	width: 300px;
	float:left;
}
.column tr td { padding: 15px; }
.column-wrap { 
	padding:0!important; 
	margin:0 auto; 
	max-width:640px!important;
}
.column table { width:100%;}
.social .column {
	width: 280px;
	min-width: 279px;
	float:left;
}
.lead-title{
	width: 34%;
    padding-left: 2%;
    font-weight: 600;
}
.lead-content{
    padding-left: 2%;
}

.lead td {
	    border: 1px solid;
		height:22px;
}
table {
	color:black;
}
/* Be sure to place a .clear element after each set of columns, just to be safe */
.clear { display: block; clear: both; }


/* ------------------------------------------- 
		PHONE
		For clients that support media queries.
		Nothing fancy. 
-------------------------------------------- */
@media only screen and (max-width: 640px) {
	
	a[class='btn'] { display:block!important; margin-bottom:10px!important; background-image:none!important; margin-right:0!important;}

	div[class='column'] { width: auto!important; float:none!important;}
	
	table.social div[class='column'] {
		width:auto!important;
	}

}
</style>
</head>
 
<body bgcolor='#FFFFFF'>
<table class='head-wrap' bgcolor='beige'>
	<tr>
		<td></td>
		<td class='header container' >
				
				<div class='content'>
				<table bgcolor='beige'>
					<tr>
						<td align=center><img style='' src='http://translatorsassociation.in/images/logo.png' /></td>
					</tr>
					<tr>
						<td style='margin: 0% 0% 0% 20%;color:#db8d39;font-size:13px;' align=center>A Global Language Translator Search Engine</td>
					</tr>
					<tr>
						<td style='color: rgb(0, 91, 138);font-size:12px;' align=center>Post Your Translation Requirements & Get Instant Response from the best Freelancers & Translation Agencies</td>
					</tr>
				</table>
				</div>
		</td>
		<td></td>
	</tr>
</table><!-- /HEADER -->


<!-- BODY -->
<table class='body-wrap'>
	<tr>
		<td></td>
		<td class='container' bgcolor='#FFFFFF'>

			<div class='content'>
			<table>
				<tr>
					<td align=center>
					<h5 class=''>Lead Details</h5>	
						<table class='lead' style='background-color:floralwhite;font-size:14px;padding:1%;border:1px solid;border-collapse:collapse;' align='left'>
						<tr>
					 <td class='lead-title'>User Name :</td>
					 
					 <td class='lead-content'>$name</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>Mobile No :</td>
					 
					 <td class='lead-content'>$mobile</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>E-Mail Id :</td>
					 
					 <td class='lead-content'>$email</td>
					 </tr> 
					 <tr>
					 <td class='lead-title'>Service Category:</td>
					 
					 <td class='lead-content'>$service</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>Source Language:</td>
					 
					 <td class='lead-content'>$slanguage</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>Target Language :</td>
					 
					 <td class='lead-content'>$tlanguage</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>Country :</td>
					 
					 <td class='lead-content'>$country</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>State:</td>
					 
					 <td class='lead-content'>$state</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>Location:</td>
					 
					 <td class='lead-content'>$location</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>Message:</td>
					 
					 <td class='lead-content'>$message</td>
					 </tr>
					 <tr>
					 <td class='lead-title'>Posting Date</td>
					 
					 <td class='lead-content'>$date</td>
					 </tr>
						</table>
						<p style='font-size:12px;'>Kindly get in touch at above mentioned details asap to know more about user requirements</p>
						
						<table style='margin-bottom:1%;background-color:white;' class='social' width='100%'>
							<tr>
								<td style='font-size:14px;font-weight:600;'>Translators Association.in also Features in-</td>
							</tr>
							<tr>
							<td style='font-size:13px;'>
							Free & Paid Packs | Premium Packs | Banners & Advertisement | Social-Business Promotions | Tenders & many more!
							</td>
							</tr>
						</table>
						
							<!-- social & contact -->
						<table class='social' width='100%'>
							<tr>
								<td>
								<h5>Warm Regards,</h5>												
												<p style='font-size:13px;'><strong>TranslatorsAssociation.in</strong><br/>
												Contact Us: TranslatorsAssociation.in@gmail.com |  info@TranslatorsAssociation.in<br/>
												For more details, visit us at: http://translatorsassociation.in</p>
									
									<span class='clear'></span>	
									
								</td>
							</tr>
						</table><!-- /social & contact -->
						
						
					</td>
				</tr>
			</table>
			</div><!-- /content -->
									
		</td>
		<td></td>
	</tr>
</table><!-- /BODY -->

<!-- FOOTER -->
<table align=center class='footer-wrap'>
	<tr>
		<td style='font-size:15px;font-weight:600;' align=center class='container'>Copyright © TranslatorsAssociation.in  | All Rights Reserved
		</td>
		<td></td>
	</tr>
</table><!-- /FOOTER -->

</body>
</html>";

$message_confirm = "
<html>
<head>
<meta http-equiv='Content-Type' content='text/html; charset=utf-8'>
<title>Untitled Document</title>
</head></head>
<body>

<table  width='55%' border='0' style='background-color: #f2f2f2;color: white;box-shadow: 2px 4px 15px rgb(0, 92, 138); border-radius:5px;    margin-left: 22%;' cellpadding='15' bgcolor='#005B8A' >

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
    border-bottom: 1px ridge rgba(0,0,0,0.1);'>Confirmation Mail</th></tr>
	
	
	<tr><th colspan='2' style='
    color: #000;
    text-align: center;
    border-bottom: 1px ridge rgba(0,0,0,0.1); font-size: 12px;'>
        Thanks for your valuable Job Post.

Your Posting has been forwarded to some<span style='color:red;'>*</span> of the related Freelancers & Agencies!!!

Interested Candidates will contact you shortly via Mail/ Call / SMS.<br/>

To get more no. of responses, Post your requirements again.

To Post another Job / Project, Kindly <a href='http://www.translatorsassociation.in/postnow/post.php'>CLICK HERE</a>
<br/>

* <span style='color:red;'>Your Queries has been posted to few related members randomly to avoid excess mails & calls.</span>
</th>
 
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
 <tbody><tr><td colspan='3' style='text-align:center'>Get Social &amp; Promote your business with us@</td></tr>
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
 <td align='left'> Copyright © TranslatorsAssociation.in </br>All Rights Reserved</td> 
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
// Confirmation mail
$email1 = new SendGrid\Email();  // multiple name will not display in to.
 $email1
	    ->addTo($email)
		->setFrom('info@translatorsassociation.in')
		->setFromName('TranslatorsAssociation.in')
	    ->setSubject("Confirmation mail")
	    ->setText('Confirmation')
	    ->setHtml($message_confirm)
	;
	$sendgrid->send($email1);
//mail($email, 'Confirmation mail', $message_confirm, $headers);
//$list = array('shahnawazalam.790@gmail.com','alam.buoyant@gmail.com');
foreach($final_email as $fmail){
	$email1 = new SendGrid\Email();
   $email1
	    ->addTo($fmail)
		->setFrom('info@translatorsassociation.in')
		->setFromName('TranslatorsAssociation.in')
	    ->setSubject($subject)
	    ->setText('Lead From TranslatorsAssociation')
	    ->setHtml($message1)
	;
	$sendgrid->send($email1);
   }
// A lead copy to admin
   $email1 = new SendGrid\Email();
   $email1
	    ->addTo('translatorsassociation.in@gmail.com')
		->setFrom('info@translatorsassociation.in')
		->setFromName('TranslatorsAssociation.in')
	    ->setSubject($subject)
	    ->setText('Lead From TranslatorsAssociation')
	    ->setHtml($message1)
	;
	$sendgrid->send($email1);
//mail('translatorsassociation.in@gmail.com', $subject, $message1, $headers);
echo "<script>
    //alert('Thanks for your valuable Job post on TranslatorsAssociation.in');
    window.location = 'post.php?success=1';
</script>";

?>