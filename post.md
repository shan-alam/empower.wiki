<?php
include $_SERVER['DOCUMENT_ROOT'].'/lib/DBConfig.php';
$con=new DBConfig();
session_start();
$post=array();
if(isset($_GET['repeat'])){
	$post=$_SESSION['ar_post'];
}
?>
<!DOCTYPE html>

<!--[if IE 7]>                  <html class="ie7 no-js" lang="en">     <![endif]-->
<!--[if lte IE 8]>              <html class="ie8 no-js" lang="en">     <![endif]-->
<!--[if (gte IE 9)|!(IE)]><!--> <html class="not-ie no-js" lang="en">  <!--<![endif]-->
<head>
<title>TranslatorsAssociation.in</title>
	<!-- Basic Page Needs
	================================================== -->
	<!-- Mobile Specific Metas
	================================================== -->
	<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=0">
	<!-- CSS
	================================================== -->
	<!-- Base + Vendors CSS -->
	 <link rel="stylesheet" href="redio.css"/>
	<link rel="stylesheet" href="<?=$con->url()?>/pages/css/bootstrap.min.css">
	<link rel="stylesheet" href="<?=$con->url()?>/pages/css/fonts/font-awesome/css/font-awesome.css">
	<link rel="stylesheet" href="<?=$con->url()?>/pages/css/fonts/entypo/css/entypo.css">
	<link rel="stylesheet" href="<?=$con->url()?>/pages/vendor/owl-carousel/owl.carousel.css" media="screen">
	<link rel="stylesheet" href="<?=$con->url()?>/pages/vendor/owl-carousel/owl.theme.css" media="screen">
	<link rel="stylesheet" href="<?=$con->url()?>/pages/vendor/magnific-popup/magnific-popup.css" media="screen">

	<!-- Theme CSS-->
	<link rel="stylesheet" href="<?=$con->url()?>/pages/css/theme.css">
	<link rel="stylesheet" href="<?=$con->url()?>/pages/css/theme-elements.css">
	<link rel="stylesheet" href="<?=$con->url()?>/pages/css/animate.min.css">
	

   

  <!-- Head Libs -->
	<script src="pages/vendor/modernizr.js"></script>

	
	<!-- Favicons
	================================================== -->
	<link rel="shortcut icon" href="images/favicons/favicon.ico">
	<link rel="apple-touch-icon" sizes="120x120" href="images/favicons/favicon-120.png">
	<link rel="apple-touch-icon" sizes="152x152" href="images/favicons/favicon-152.png">
	
	<!---popup-->
        <link rel="stylesheet" type="text/css" href="<?=$con->url()?>/reveal/reveal.css" media="screen">
        <script type="text/javascript" src="<?=$con->url()?>/reveal/jquery-1.4.4.min.js"></script>
        <script type="text/javascript" src="<?=$con->url()?>/reveal/jquery.reveal.js"></script>
	
	<script src="<?=$con->url()?>/js/countries.js" type="text/javascript"></script>
<script type="text/javascript" src="<?=$con->url()?>/postnow/ajax.js"></script>

<!-- Form validation start -->
<link rel="stylesheet" type="text/css" href="<?=$con->url()?>/postnow/js/validetta.css">
<script src="<?=$con->url()?>/postnow/js/jquery.min.js"></script>
<script type="text/javascript" src="<?=$con->url()?>/postnow/js/validetta-min.js"></script>
<script type="text/javascript">
$(function(){
	$('#exm1').validetta({
		customReg : {
			regname : {
				method : /^[\+][0-9]+?$|^[0-9]+?$/,
				errorMessage : 'Custom Reg Error Message !'
			},
            // you can add more
			example : { 
				method : /^[\+][0-9]+?$|^[0-9]+?$/,
				errorMessage : 'Lan mal !'
			}
		},
        realTime : true
	});
});

// language selection during registration
function process(srv)
{      
	var request = checkAjax();	
	//var val = document.getElementById('lng').value;
    //alert('hello'+srv);
    var url = "<?=$con->url()?>/postnow/change-lang.php?val="+srv;
	
	request.onreadystatechange = callFun;    //function that u wanna create...
	request.open('GET',url,true);
	request.send(null);	
	
	function callFun()
	{
		if(request.readyState == 4)
		{
			document.getElementById("display").innerHTML = request.responseText;
			document.getElementById("hide").style.display='none';
		}
		else
		{
			document.getElementById("display").innerHTML = "<img src='<?=$con->url()?>/postnow/bx_loader.gif'>";
		}
	}
	
}

</script>
	
</head>
<body>
<!--popup(alam bhai yha se popup lena ok)-->
	


<style>
.overlay {
  position: fixed;
  z-index: 999;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.7);
  transition: opacity 500ms;
  visibility: hidden;
  opacity: 0;
}
.overlay:target {
  visibility: visible;
  opacity: 1;
}

.popup {
  margin: 70px auto;
  padding: 20px;
  background: #fff;
  border-radius: 5px;
  width: 35%;
  height:55%;
  position: relative;
  transition: all 5s ease-in-out;
}

.popup h2 {
  margin-top: 0;
  color: #333;
  font-family: Tahoma, Arial, sans-serif;
}
.popup .close {
  position: absolute;
  top: 20px;
  right: 30px;
  transition: all 200ms;
  font-size: 30px;
  font-weight: bold;
  text-decoration: none;
  color: #333;
}
.popup .close:hover {
  color: red;
}
.popup .content {
  max-height: 30%;
  overflow: auto;
}

@media screen and (max-width: 700px){
  .box{
    width: 70%;
  }
  .popup{
    width: 70%;
  }
}
</style>

<div id="thankyou" class="overlay">
<div class="popup">
<img src="http://translatorsassociation.in/images/logo.png" style="width: 88%;"><hr>
<h3 style="font-family: -webkit-body;text-align: center;color:#045D8B;">Thank you!</span></h3>
<h6 style="font-family: -webkit-body;text-align: center;"> Your Posting has been forwarded to some<span style="color:red;">*</span>of the related Freelancers & Agencies!!!</h6>
<a  class="close" href="<?=$con->url()?>/Home">&times;</a>
<h6 style="font-family: -webkit-body; text-align: center;">To get more no. of responses, Post your requirements again.</h6>
<h6 style="font-family: -webkit-body; text-align: center;text-align: center;">To post another Job / Project, Kindly <a href="<?=$con->url()?>/Post-Project?repeat=1"><span style="
    font-size: 12.5px;
    font-weight: bold;
"> CLICK HERE</span></a></h6>
<h6 style="color:red;font-family: -webkit-body;text-align: center;font-size:12px;">* Your Queries has been posted to few related members randomly to avoid excess mails & calls.</h6>
</div>
</div>
<!--popup end-->
<a class="button" id='pop12' style="display:none;" href="#thankyou">Let me Pop up</a>
<?php
if(isset($_GET['success'])){
	echo "<script>
 $('#pop12')[0].click();
</script>";
}
?>
	<a href="<?=$con->url()?>/Post-Project" style="position:fixed; top:220px; float:left; z-index:999;"><img src="<?=$con->url()?>/upload/others/post.png"></a>
	<a href="#" data-reveal-id="myModal" class="myButton pos" style="margin-right:-20px; padding:2px 20px;">Contact Us</a>
    <a href="<?=$con->url()?>/Register" style="position:fixed; top:200px; right:0; z-index:999;"><img src="<?=$con->url()?>/upload/others/enquiry.png"></a>

	

	<div class="site-wrapper">

		<!-- Header -->
			<header class="header header-menu-fullw">

			<div class="header-top">
				<div class="container">
					
					<div class="header-top-right">
						<a href="<?=$con->url()?>/Login"" class="btn btn-sm"><i class="fa fa-sign-in"></i> Login</a><a href="<?=$con->url()?>/Register" class="btn btn-sm"><i class="fa fa-unlock"></i> SignUp</a>
						<a href="Post-Project" id="buton" class="btn btn-sm">Post a project</a>
					</div>
				</div>
			</div>
			<div class="header-main">
				<div class="container">
					<!-- Logo -->
					<div class="logo">
						<a href="<?=$con->url()?>/Home"><img src="<?=$con->url()?>/images/logo.png" alt="Handyman"></a>
						<!-- <h1><a href="index.html"><span>Handy</span>Man</a></h1> -->
					</div>
					<!-- Logo / End -->

					<button type="button" class="navbar-toggle">
						<i class="fa fa-bars"></i>
					</button>

					<!-- Navigation -->
					<nav class="nav-main">
						<div class="nav-main-inner">
							<ul data-breakpoint="992" class="flexnav">
								<li><a href="<?=$con->url()?>/Home">Home</a></li>
								<li><a href="<?=$con->url()?>/About-Us">About Us</a></li>
								<li><a href="<?=$con->url()?>/faq">FAQ's</a></li>
								<li><a href="<?=$con->url()?>/Product-Services">Product & Services</a></li>
								<li><a href="<?=$con->url()?>/Contact-Us">Contacts</a></li>
							</ul>
						</div>
					</nav>
					<!-- Navigation / End -->

				</div>
			</div>
			
		</header>
		<!-- Header / End -->


		<!-- Main -->
		<div class="main" role="main" style="margin-top:8%;">

			<!-- Page Heading -->
			<section class="page-heading">
				<div class="container">
					<div class="row">
						<div class="col-md-12">
							<h1 style="    font-family: -webkit-pictograph; font-size: 24px;    text-transform: initial;">Post a Project  | Post a Job | Post Your Requirements<span style="font-size:12px;color:#FFA54A;">&nbsp;*</span><span style="font-size:12px;">Free<span></h1>
<h1 style="font-family:-webkit-pictograph;font-size: 20px;    text-transform: initial;">Post Your Translation Requirements | Get Instant Response from Freelancers & Translation Agencies!!!</h1>
						</div>
					</div>
				</div>
			</section>
			<!-- Page Heading / End -->
			

			<!-- Page Content -->
			<section class="page-content" style="padding-top:0px; padding-bottom:30px;">
				<div class="container">
					
					<div class="row">
						 <form id="exm1" action="<?=$con->url()?>/postnow/lead_function.php" method="post">
                        <h2 class="postheading"style="text-align: center;"></h2> 
                        <table width="80%" height="auto" cellspacing="25"style="    margin-left: 118px;">
                        <tr>
                        <td width="50%"style=" color: black;">
                             &nbsp; Full Name &nbsp;<span class="star"style="color:red;">*</span><br><input type="text" name="name" <?php if(!empty($post)){echo "value='{$post['name']}'";}?> class="inp-1" data-validetta="required"  style="    width: 250px;    border: 1px solid rgb(108, 105, 105);box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0); height: 33px;">
	                    </td> 
                         <td width="50%"style=" color: black;">
                             &nbsp; Mobile No &nbsp;<span class="star"style="color: red;">*</span><br><input type="text" name="mobile" <?php if(!empty($post)){echo "value='{$post['mobile']}'";}?>  class="inp-1" data-validetta="number,minLength[10],maxLength[14],required"  style="width: 250px;    border: 1px solid rgb(108, 105, 105);box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);height: 33px;">
	                    </td>
                        
                         <td width="50%"style=" color: black;">	
                            &nbsp; Email Id &nbsp;<span class="star"style="color:red;">*</span><br><input type="text" name="email" <?php if(!empty($post)){echo "value='{$post['email']}'";}?> class="inp-1" data-validetta="email,required"style="width: 250px;  border: 1px solid rgb(108, 105, 105);box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);height: 33px;">
	                    </td> 
                        
                         </tr> 
                            <tr id="hide"> 
							<td width="50%"style=" color: black;">
                        &nbsp;Services <span class="star"style="color: red;">*</span><br><select class="inp-2" onchange="process(this.value);" data-validetta="required" <?php $brcolor='rgb(108, 105, 105)'; if(!empty($post)){$brcolor='#ff3200';}?> style="width: 250px; border: 1px solid <?=$brcolor?>;box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);    height: 33px;
    border-radius: 5px;"><option value="">select</option> 
	<option value="Translation">Translation</option>
                                                <?php
                                                $srvc = $con->fetch("services WHERE service NOT IN ('Translation','Others') order by service");
                                                while ($srv = mysql_fetch_assoc($srvc)) {
                                                    echo " <option value='{$srv['service']}'>{$srv['service']}</option>";
                                                }
                                                ?>
												<option value="Others">Others</option>
  
</select>
    </td>
     <td width="50%"style=" color: black;">
                        &nbsp; Source Language <span class="star"style="color:red;">*</span><br><select class="inp-2" <?php $brcolor='rgb(108, 105, 105)'; if(!empty($post)){$brcolor='#ff3200';}?> style="width: 250px;  border: 1px solid <?=$brcolor?>;box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);    height: 33px;
    border-radius: 5px;"> <option value="">Select</option>
  <?php
                                                $lng = $con->fetch('languages order by languages asc');
                                                while ($lang = mysql_fetch_assoc($lng)) { 
                                                    echo " <option value='{$lang['languages']}'>{$lang['languages']}</option>";
                                                }
                                                ?>
  </select></td>
    
   <td width="50%"style=" color: black;">
                        &nbsp; Target Language <span class="star"style="color:red;">*</span><span style="color:red;font-size:11px;" >(if applicable)</span><br><select class="inp-2" <?php $brcolor='rgb(108, 105, 105)'; if(!empty($post)){$brcolor='#ff3200';}?> style="width: 250px;    
                        border: 1px solid <?=$brcolor?>;box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);  height: 33px;
    border-radius: 5px;"> <option value="">Select</option>
  <?php
                                                $lng = $con->fetch('languages');
                                                while ($lang = mysql_fetch_assoc($lng)) {
                                                    echo " <option value='{$lang['languages']}'>{$lang['languages']}</option>";
                                                }
                                                ?>
  </select></td>
    
       </tr> 
       <tr id="display">
                        </tr>
    <tr> <td width="50%"style=" color: black;">
    &nbsp;Country <span class="star"style="color: red;">*</span><br><select class="inp-2"  id="country" name="country" data-validetta="required" style="width: 250px;     border: 1px solid rgb(108, 105, 105);box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);    height: 33px;
    border-radius: 5px;"></select>
    </td>
    <td width="50%"style=" color: black;">
    &nbsp; State <span class="star"style="color: red;">*</span><br><select class="inp-2" id="state" name="state" data-validetta="required" style="width: 250px;    border: 1px solid rgb(108, 105, 105);box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);    height:33px;
    border-radius: 5px;"></select>
    <script language="javascript">
    populateCountries("country", "state");
	<?php if(!empty($post)){ ?>
	// Select state in repeat posting condition
	var stateElement = document.getElementById("state");
	stateElement.length=0;	// Fixed by shahnawaz
	stateElement.options[0] = new Option('Select State','');
	//stateElement.selectedIndex = 0;
	var sIndex = country_arr.indexOf('<?=$post['country']?>')+1;
	var state_arr = s_a[sIndex].split("|");
	for (var i=0; i<state_arr.length; i++) {
		stateElement.options[stateElement.length] = new Option(state_arr[i],state_arr[i]);
	}
	$("#country").val('<?=$post['country']?>');
	$("#state").val('<?=$post['state']?>');
	<?php } ?>
    </script>
    </td>
 <td width="50%"style=" color: black;">
 <br>&nbsp; Location <br><input type="text" name="location" <?php if(!empty($post)){echo "value='{$post['location']}'";}?> class="inp-1" style="width: 250px;border: 1px solid rgb(108, 105, 105);box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0); height: 33px;">
</td>
</tr>
<tr>
<td colspan=3 style=" color: black;">&nbsp;Requirements &nbsp;(Text upto 200 words)<br/><textarea  maxLength=200; name="message"  style="width: 100%;height: 120px;
border: 1px solid rgb(108, 105, 105);border-radius: 5px; box-shadow: 0px 0px 6px -1px  rgb(0, 0, 0);  padding-left: 10px; " placeholder="Please don't use digit like 1, 2 ..etc">
</textarea></tr>
<tr> <td style="float: right;margin-right: -123%;margin-top: 9%;color: rgb(232, 77, 28);">Provide Response/Services:-&nbsp;
<input type="radio" name="range" value="global" id="radio4" class="css-checkbox" />
<label for="radio4" title="By Selecting 'Global' option, you will get response from Global Experts !" class="css-label radGroup2">Globally</label>
<input type="radio" name="range" value='country' id="radio5" class="css-checkbox" checked="checked"/>
<label for="radio5" title=" By Selecting 'Within Same Country' option (Default), you will get response from Experts within same country of Job Posting!" class="css-label radGroup2">Within Same Country</label>
<input type="radio"  name="range" value='state' id="radio6" class="css-checkbox" />
<label for="radio6" title="By Selecting 'Local' option, you will get response from Experts within same State or Locally of Job Posting." class="css-label radGroup2">Locally</label></td>
            
<td>          
<br><input type="submit" value="Submit" name="submit"  style=" float: right; margin-right: -249px; width: 144px; height: 39px;border-radius: 3px; font-size: 19px;    color: #814400;
background: -webkit-linear-gradient(rgb(255, 223, 15),rgb(255, 149, 13));    background:-moz-linear-gradient(rgb(255, 223, 15),rgb(255, 149, 13));" >
    
    </td></tr>
    

</table>
</form>

	<!-- CSS -->
	
	<!-- End Page Content -->
	

			</div>

					<br><br>
				</div>
			</section>
			<!-- Page Content / End -->
			
			<?php include $_SERVER['DOCUMENT_ROOT']."/postnow/footer.php"; ?>
			

</body>
</html>