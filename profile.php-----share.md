<!DOCTYPE html>
<?php
include 'lib/DBConfig.php';
$con = new DBConfig();
session_start();

if(!isset($_GET['id'])){
    echo"<script>window.location='index.php'</script>";
}
$ids = $_GET['id'] - 111111;
$result = $con->findByQuery("SELECT * FROM register WHERE id = '$ids'");
$res = mysql_fetch_assoc($result);
if(empty($res)){
    echo"<script>alert('Something went wrong');window.location='index.php'</script>";
}
?>
<html>
<head>
    <meta charset="utf-8">
	<title>TranslatorsAssociation.in</title>
<meta property="og:site_name" content="Translators Association">
  <meta property="og:title" content="Post a Job | Get Instant Response | Join us for FREE">
  <meta property="og:description" content="We provide fast, free, reliable and comprehensive information to our users, and connect directly buyers to sellers or Users to Advertisers via instant auto mail & SMS services.
It’s a community-- a group of language professionals that includes translators, interpreters, translation companies, freelancers and related allied work experts with millions of users / visitors worldwide. We work to provide a marketplace platform with thousands of language pros exchange job.">
  <meta property="og:type" content="website">
  <meta property="og:image" content="http://demo-buoyant.in/translator/images/share-logo.jpg"><!-- link to image for socio -->
  <meta property="og:url" content="http://demo-buoyant.in/translator/">
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js" type="text/javascript"></script>
    <script src="user-profile/profile/tabcontent.js" type="text/javascript"></script>   
    <style>
body
{
font-family:Arial, Helvetica, sans-serif;
font-size:14px;
}
.editbox
{
display:none

}
td
{
padding:20px 7px;
color:rgb(0, 25, 35);
border-bottom:1px solid #ccc;
}
.editbox
{
font-size:14px;
width:270px;
background-color: #FFFFFF;
  border-radius: 5px;
  border: solid 1px #5B757F;
padding:4px;
}

th
{
font-weight:bold;
text-align:left;
padding:4px;
}
.head
{
background-color:#333;
color:#FFFFFF

}
.left-colum{
	float:left;
	width:22%;
	margin:2% 1% 2% 0px;
	
	}
.right-colum{
	float:left;
	width:77%;
	
	margin-top:65px;
	
	}
	.tabcontents_1{
		height:auto;
		width: 85%;
		 margin: 0 auto;
		 
	  background-color: rgba(255, 255, 255, 0.9);
  box-shadow: 4px 5px 19px -5px rgba(0,0,0,0.75);
  border-radius: 0 3px 3px 3px;
  }
 ul.left-nav{
	 margin-top:40px;
	 padding:0;
	 list-style:none;
	 }
 ul.left-nav li a{
	 padding:14px 40px;
	 font-weight:600;
	 color:#fff;
	 text-decoration:none; 
	 border-bottom:1px solid #fff;
	 border-left:2px solid #ED8510;
	 display:block;
	 background:#ED8510;
	 transition-duration:0.3s;
	 -webkit-transition-duration:0.3s;
	 -moz-transition-duration:0.3s;
	 -o-transition-duration:0.3s;
	
	 }
	 ul.left-nav li a:hover, /*ul.left-nav li a:focus,*/ ul.left-nav li a.active{
		 color:#fff;
	  display:block;
	  border-left:10px solid #001923;
	 /*border-left-color:#003;*/
	 transition-duration:0.5s;
	 -webkit-transition-duration:0.5s;
	 -moz-transition-duration:0.5s;
	 -o-transition-duration:0.5s;
	 background:rgb(0, 102, 154);
	
	 }




.fix-nav {
 /* this make our menu fixed top */
    z-index: 9999;
    position: fixed;
    left: 7.5%;
    top: 0;
    width: 18.9%;
	
}
 
.fix-body {
 /* this will adjust body top margin to prevent content jumping when nav gets fix  */
    margin-top: 50px;
	 
 /* adjust as per height of your menu */;
}



 
/*table{
	border-collapse:collapse;
	
	
	}
td{
	padding:15px 5px;
	text-align:center;
	color:#fff;
	
	}
tr.top-td td:nth-child(even) { background:#006A55;}
tr.top-td td:nth-child(odd) {background:#1F8A70;}*/
</style>
    <link href="user-profile/profile/template1/tabcontent.css" rel="stylesheet" type="text/css" />
	<link rel="stylesheet" type="text/css" href="reveal/reveal.css" media="screen">
        <script type="text/javascript" src="reveal/jquery.reveal.js"></script>
<link rel='stylesheet' type="text/css" href='user-profile/profile/template1/button.css'/>

                <style>
table {
    width:70%;
}
table, th, td {
    border: 1px solid black;
    border-collapse: collapse;
}
th, td {
    padding: 5px;
    text-align: left;
	//width: 50%;
}
table#t01 tr:nth-child(even) {
    background-color: #eee;
}
table#t01 tr:nth-child(odd) {
   background-color:#fff;
}
table#t01 th	{
    background-color:#fff;
    color: black;
}
</style>
</head>
<body style="background:url(images/blurback.jpg); font-family:Arial; margin:0 auto; overflow-x:hidden;">


<div id="wrapper">
         <div class="mini-header">
              <img src="images/logo.png"> 
              <div class="logoutbtn" style="margin-right:2%; width:22%;"><a href="user-profile/profile/update-profile.php"><?php if($res['UserType']=='Company'){
			  echo $res['CompanyName'];}else{
				  echo $res['Name'];
			  }?></a> &nbsp; &nbsp;<a href="user-profile/register.php"><input type="button" value="Sign Up" class="btn"></a></div> 
               <div class="menu">
                   <ul>
                   <a href="index.php"><li>Home</li></a>
                   <a href="about.php"><li>About Us</li></a>
                   <a href="faqs.php"><li>FAQs</li></a>
                   <a href="services.php"><li>Product & Services</li></a>
                   <a href="contact.php"><li>Contact Us</li></a>
                   </ul>
                   </div>
              
         </div>
	<div class="header">
        
        <div class="container">
                                    <div id='preview' style="z-index:500;"></div>
                                        <a href=javascript:void(0);>
                                            <img <?php
                                            $image = $res['UploadPicture'];
                        if ($image != '') {
                            echo "src='user-profile/images/{$image}'";
                        } else {
                            echo "src='images/1.jpg'";
                        }
                        ?> height="170" width="170" alt=""></a>
                                    </div>


		<div class="bottomline"><p><marquee></marquee></p></div>

		<div class="companybox">
                        <?php 
                        if($res['UserType']=='Company'){
                       echo $res['CompanyName'];
                   echo "<br/><p style='color:#ED8510;font-size:13px;font-style: oblique;'>".$res['TagLine']."</p>";
                        } else {
                       echo $res['Name'];
                        }
                        ?></div>
                
</div>
<a href="#" data-reveal-id="myModal" class="myButton pos" style="margin-right:-20px; padding:2px;">Contact Us</a>
<!--end header   --> 


               	<div class="maincontainer">
				<div class="tabcontents" style="width: 100%;">
                 		<h2 style="color:#ED8510;"> &nbsp;Account Details </h2>
<table id="t01">
  <tr>
    <td width='25%'>Name:</td>
<td width='75%'><span><?=$res['Name']?></span> </td>	    
  </tr>
  <?php
  if($res['UserType'] != 'Freelancer'){
  ?>
  <tr>
    <td width='25%'>Company :</td>
    <td width='75%'><span><?=$res['CompanyName']?> </td>
  </tr> 
  <?php }?>
  <tr>
    <td width='25%'>Email :</td>
    <td width='75%'><a href="javascript:void(0)" onClick="lightbox_open('shah@gmail.com','2');">Click To Contact</a></td>		
    
  </tr>
  <tr>
    <td width='25%'>Mobile :</td>
    <td width='75%'><a href="javascript:void(0)" onClick="lightbox_open('shah@gmail.com','2');">Click To Contact</a></td>		
   
  </tr>
</table>
 </br>
<h2 style="color:#ED8510;"> &nbsp;Services</h2>
<table id="t01">
    <td width='25%'>Services :</td>
    <td width='75%'><?=$res['ServicesCategory'];?></td>		
   
  </tr>
  <tr>
    <td width='25%'>Languages:</td>
	<td width='75%'><span style="word-wrap: break-word"><?php echo htmlentities($res['Languages']);?></span></td>
  </tr>
</table></br>
 </div>
               <div style="clear:both;"></div>  
     <div style="clear:both;"></div>
</div>
        <div class="mini-footer">
            <div class="col-sm-8" style="float:left; width:60%;">
								Copyright &copy;   <a href="index.php" style="color:#fff;">TranslatorsAssociation.in</a> &nbsp;| &nbsp;All Rights Reserved
							</div>
							<div class="col-md-3" style="float:left; width:40%;">
								<span class="st_facebook_large" displaytext="Facebook" st_processed="yes"><a href="https://www.facebook.com/TranslatorsAssociation.in" target="_blank"><span style="text-decoration:none;color:#000000;display:inline-block;cursor:pointer;" class="stButton"><span class="stLarge" style="background-image: url(http://w.sharethis.com/images/facebook_32.png);"></span></span></a></span>
								<span class="st_twitter_large" displaytext="Tweet" st_processed="yes"><a href="https://twitter.com/TransAsso" target="_blank"><span style="text-decoration:none;color:#000000;display:inline-block;cursor:pointer;" class="stButton"><span class="stLarge" style="background-image: url(http://w.sharethis.com/images/twitter_32.png);"></span></span></a></span>
								<span class="st_linkedin_large" displaytext="LinkedIn" st_processed="yes"><a href="http://in.linkedin.com/pub/translators-association-in/a2/328/a57/" target="_blank"><span style="text-decoration:none;color:#000000;display:inline-block;cursor:pointer;" class="stButton"><span class="stLarge" style="background-image: url(http://w.sharethis.com/images/linkedin_32.png);"></span></span></a></span>

								<a href="https://plus.google.com/+TranslatorsAssociation" target="_blank"><img src="images/gp.png" style=" margin-top: -25px;"></a>
<span class='st_email_large' displayText='Email'></span>

<!--<span class='st_googleplus'  displayText='Google +'></span>-->
																<iframe src="//www.facebook.com/plugins/share_button.php?href=http://http://translatorsassociation.in/%2F&amp;layout=button_count" scrolling="no" style="border: medium none; overflow: hidden; height: 18px;" allowtransparency="true" frameborder="0"></iframe>
			<p>
<span class="st_googleplus" displayText='share' style="text-transform: lowercase; color: rgb(0, 0, 0); 
display: inline-block; cursor: pointer; float: right; margin-right: 30%;background-color: #D54432;  margin-left: 12px;  margin-top: -21px;">
</span>


<!--<span class='st_googleplus'  displayText='Google +'></span>-->	</p>	
							</div>
            </div>
			<script type="text/javascript">var switchTo5x=true;</script>
			<script type="text/javascript" src="http://w.sharethis.com/button/buttons.js"></script>
			<script type="text/javascript">stLight.options({publisher: "af09fc24-1a31-4649-9edc-67c491e64581", doNotHash: false, doNotCopy: false, hashAddressBar: false});</script>
			<div id="myModal" class="reveal-modal">  <h4 style="color:#FFF; text-align:center;">Send Us an instant Query /Suggestion/Complaints/Feedback</h4> 
        <form action="query-mail.php" method="post">
            <input type="text" name="name" placeholder="Name" required="required"/>
            <input type="email" name="email" placeholder="Email" required="required"/>
            <input type="text" name="mobile" placeholder="Mobile" required="required"/>
            <input type="text" name="location" placeholder="Location" required="required"/>
            <textarea name="Comment" class="msg" placeholder="Comment"></textarea>
            <input type="submit" value="submit" name="submit" class="myButton">
        </form>
        <a class="close-reveal-modal">&#215;</a> </div>
		
	<!-- popup start -->	
<style>
#fade{
    display: none;
    position: fixed;
    top: 0%;
    left: 0%;
    width: 100%;
    height: 100%;
    background-color: #000;
    z-index:1001;
    -moz-opacity: 0.7;
    opacity:.70;
    filter: alpha(opacity=70);
}
#light{
        border-radius: 4px;
    display: none;
    position: absolute;
    top: 30%;
    left: 25%;
    width: 661px;
    height: 460px;
   
    margin-top: -100px;                 
    padding: 10px;
    border: 2px solid #FFF;
    background:rgba(30, 138, 163, 0.7) url(modal-gloss.png) no-repeat;
    z-index:1002;
    overflow:visible;
	    font-size: 22px;
}
.traversing{width: 357px;
    height: auto;
	float:right;
	top:200px;
    background: #000;
    color: #fff;
    z-index: 9999;
    position: fixed;
    padding: 8px;
}
</style>
<script type="text/javascript">
$(".traversing").hide();

$(".traverse").live('click', function(){
            $(this).next("p.traversing").slideDown();
            $(this).removeClass('traverse');
            $(this).addClass('traversed');
        });

$(".traversed").live('click', function(){
            $(this).next("p.traversing").slideUp();
            $(this).removeClass('traversed');
            $(this).addClass('traverse');
        });

</script>

<script>
window.document.onkeydown = function (e)
{
    if (!e){
        e = event;
    }
    if (e.keyCode == 27){
        lightbox_close();
    }
}

function lightbox_open(email,id){
	$("#umail").val(email);
	$("#uid").val(id);
	$("#"+id).css("background","antiquewhite");
    window.scrollTo(0,0);
    document.getElementById('light').style.display='block';
    document.getElementById('fade').style.display='block';  
}
function lightbox_close(){
    document.getElementById('light').style.display='none';
    document.getElementById('fade').style.display='none';
}

</script>

<div id="light">
<div style="top: 17.5px; left: 459.5px; display: block;" id="dialog" class="window">
<p style="color: #ffec64;text-decoration:underline; font-weight:400;text-align: center;"><strong>Query From</strong></p>
    <form action="#" id="exm1" method="post">
    <div id="lorem"><center>
    <div class="col-md-6">
	<input type='hidden' name='url' value='<?=$uri?>'>
	<input type='hidden' name='country' value='<?=$country?>'>
	<input type='hidden' name='state' value='<?=$state?>'>
	<input type='hidden' name='service' value='<?=$service?>'>
	<input type='hidden' name='language' value='<?=$language?>'>
	<input type='hidden' name='uid' id='uid' value=''>
	<input type='hidden' name='umail' id="umail" value=''>
										<div class="form-group">
											
											<input type="text" class="form-control" name="name" id="name" required placeholder="Name*">
										</div>
									</div>
   
	<div class="col-md-6">
										<div class="form-group">
										
											<input type="text" class="form-control" name="email" style="border-bottom: 1px solid #DFDFDF;" required placeholder="E-mail*">
										</div>
									</div>

	<div class="col-md-6">
										<div class="form-group">
											
											<input type="text" class="form-control" name="mobile" required placeholder="Mobile No*">
										</div>
									</div>
<div class="col-md-6">
										<div class="form-group">
											
											<input type="text" class="form-control" name="location" required placeholder="Locality*">
										</div>
									</div>
<div class="col-md-12">
										<div class="form-group">
											
											<textarea data-msg-required="Please enter your message." rows="7" class="form-control" name="comment" id="message"style="height: 85px;background:none;color:#fff;margin-top:22px;margin-bottom:20px;width: 96%;" placeholder="Message*"></textarea>
										</div>
									</div>
	

	
	<div class="col-md-12">
										<input type="submit" value="Send Message" class="btn btn-primary" data-loading-text="Loading...">
									</div>

	</center>
    </div>
   
</form>
  </div></div>
<div id="fade" onClick="lightbox_close();"></div> 
        <!-- Page Content / End -->

</body>
</html>