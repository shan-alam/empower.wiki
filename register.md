<?php
error_reporting(0);
session_start();
ob_start();
include '../lib/DBConfig.php';
$con = new DBConfig();
//See the value of users.
if ($_SERVER['REQUEST_METHOD'] == "POST") {
    $arr = array_map('mysql_real_escape_string',$_POST);
    @extract($arr);
	$flag=true;
	//var_dump($arr);die;
        $_name = $_fname . ' ' . $_lname;
		if(trim($_name)==''){echo "<script>alert('Please Enter Your Name');</script>"; $flage=false;}
		if(trim($_email)==''){echo "<script>alert('Please Enter Your Email');</script>"; $flage=false;}
		if(trim($_mob)==''){echo "<script>alert('Please Enter Your Mobile');</script>"; $flage=false;}
		if(trim($_pass)==''){echo "<script>alert('Please Enter Your Password');</script>"; $flage=false;}
		if(trim($_addr1)==''){echo "<script>alert('Please Enter Your Address');</script>"; $flage=false;}
		if(trim($_country)==''){echo "<script>alert('Please Select Your Country');</script>"; $flage=false;}
		if(trim($_state)==''){echo "<script>alert('Please Select Your State');</script>"; $flage=false;}
		if(trim($_languages)==''){echo "<script>alert('Please Select Your Languages');</script>"; $flage=false;}
		if(trim($_services)==''){echo "<script>alert('Please Select Your Services');</script>"; $flage=false;}
		if($flag){
			$table = "register";
			$pass1 = md5($_pass);
			$field = "(Name,Email,Mobile,UserType,Listing,CreationTime,status,Password,ServicesCategory,Languages,AddressLine1,AddressLine2,State,Country,CompanyName) 
			values ('$_name','$_email','$_mob','$type','Free Listing',now(),'2','$pass1','$_services','$_languages','$_addr1','$_addr2','$_state','$_country','$_company')";
			$num = $con->check($table, "Email", $_email);
			$monum = $con->check($table, "Mobile", $_mob);
			if ($num == "0" && $monum=="0") {
				$result = $con->insert($table, $field);
				
			    //include "$con->url()/mail/reg-detail.php";
				
				// Redirect to profile after registration.
				$_SESSION['UserId']=$_email;
			    echo"<script>window.location='".$con->url()."/newProfile';</script>";
			}else {
				echo "<script>alert('Sorry email id or mobile number is already Exist!!!');</script>";
			}
		}else{
			echo "<script>alert('Something went wrong...');</script>";
		}
    
    }

?>
<!DOCTYPE html>

<!--[if IE 7]>                  <html class="ie7 no-js" lang="en">     <![endif]-->
<!--[if lte IE 8]>              <html class="ie8 no-js" lang="en">     <![endif]-->
<!--[if (gte IE 9)|!(IE)]><!--> <html class="not-ie no-js" lang="en">  <!--<![endif]-->
<head>

	<!-- Basic Page Needs
	================================================== -->
	<meta charset="utf-8">
	<title>TranslatorsAssociation.in</title>
<meta property="og:site_name" content="Translators Association">
  <meta property="og:title" content="Post a Job | Get Instant Response | Join us for FREE">
  <meta property="og:description" content="We provide fast, free, reliable and comprehensive information to our users, and connect directly buyers to sellers or Users to Advertisers via instant auto mail & SMS services.
It’s a community-- a group of language professionals that includes translators, interpreters, translation companies, freelancers and related allied work experts with millions of users / visitors worldwide. We work to provide a marketplace platform with thousands of language pros exchange job.">
  <meta property="og:type" content="website">
  <meta property="og:image" content="<?php echo $con->url();?>/images/share-logo.jpg"><!-- link to image for socio -->
  <meta property="og:url" content="<?php echo $con->url();?>">

	<!-- ================================================== -->
	<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=0">
	<!-- CSS  ================================================== -->
	<!-- Base + Vendors CSS -->
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/css/bootstrap.min.css">
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/css/fonts/font-awesome/css/font-awesome.css">
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/css/fonts/entypo/css/entypo.css">
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/vendor/owl-carousel/owl.carousel.css" media="screen">
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/vendor/owl-carousel/owl.theme.css" media="screen">
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/vendor/magnific-popup/magnific-popup.css" media="screen">
    <link rel="stylesheet" href="<?php echo $con->url();?>/user-profile/css/style_register.css" type="text/css" />
    <link type="text/css" rel="stylesheet" href="<?php echo $con->url();?>/user-profile/css/mystyle.css" />
	<link rel="stylesheet" href="<?php echo $con->url();?>/postnow/redio.css"/>
       
       
        
	<!-- Theme CSS-->
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/css/theme.css">
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/css/theme-elements.css">
	<link rel="stylesheet" href="<?php echo $con->url();?>/pages/css/animate.min.css">
	

   <style>
   .btn-select{
    background-image: -webkit-linear-gradient(top,#007aa2, #41c1eb );
    background-image: -moz-linear-gradient(top,#007aa2, #41c1eb );
    padding: 2px 20px;
    font-size: 18px;
    border: 1px solid #1D3871;
    letter-spacing: 1px;
    color: #fff;
    width: 125px;
    line-height: 30px;
    font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    -moz-box-shadow: 1px 1px 3px #1D3871;
    -webkit-box-shadow: 1px 1px 3px #1D3871;
    box-shadow: 1px 1px 3px #1D3871;
    cursor: pointer;
   }
   .reg-err{
    border:1px solid red !important;
   }
   </style>

  <!-- Head Libs -->
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"></script>
  <script src="http://ajax.aspnetcdn.com/ajax/jquery.validate/1.13.1/jquery.validate.js"></script>
   <script type="text/javascript" src="js/jquery.leanModal.min.js"></script>
   <script src="<?php echo $con->url();?>/newProfile/js/pair-select.min.js"></script>
   <script src="<?php echo $con->url();?>/newProfile/js/ajax.js" type="text/javascript"></script>
   <script>
   // for selecting value

$(document).ready( function(){
	// for services
	
	$('#MasterSelectBox_Services').pairMaster();

	$('#btnAdd1').click(function(){
	    var type = $("input[name='type']:checked").val();
		if(type=='Freelancer'){
	    var count = $("#PairedSelectBox_Services option").length;
		var cnt = $("#MasterSelectBox_Services :selected").length;
		if(count >= 2 || cnt > 2){
		    alert('Freelancer Can Select Only 2 Services'); return;
		  }
		}
		$('#MasterSelectBox_Services').addSelected('#PairedSelectBox_Services');
	});

	$('#btnRemove1').click(function(){
		$('#PairedSelectBox_Services').removeSelected('#MasterSelectBox_Services'); 
	});
	
	// for languages
		$('#MasterSelectBox_Languages').pairMaster();

	$('#btnAdd').click(function(){
	  var type = $("input[name='type']:checked").val();
		if(type=='Freelancer'){
	    var count = $("#PairedSelectBox_Languages option").length;
		var cnt = $("#MasterSelectBox_Languages :selected").length;
		if(count >= 3 || cnt > 2){
		  alert('Freelancer Can Select Only 2 Languages'); return;
		 }
		}
		$('#MasterSelectBox_Languages').addSelected('#PairedSelectBox_Languages');
	});

	$('#btnRemove').click(function(){
		$('#PairedSelectBox_Languages').removeSelected('#MasterSelectBox_Languages');
	});
	
	// click event for user type
	$('.userType').click(function(){
		var type = $("input[name='type']:checked").val();
		$('#PairedSelectBox_Services').html('');
		$('#PairedSelectBox_Languages').html('<option disabled>English</option>');
		if(type=='Company'){
			$('#company').show();
		}else{
			$('#company').hide();
		}
		
		//alert(type);
	});
});
</script>
<script>
$(document).ready(function(){
   $("#modal_trigger2").leanModal({top: 200, overlay: 0.6, closeButton: ".modal_close"});
	var current = 1;
	
	widget      = $(".step");
	btnnext     = $(".next");
	btnback     = $(".back"); 
	btnsubmit   = $(".submit");
 
	// Init buttons and UI
	widget.not(':eq(0)').hide();
	hideButtons(current);
	setProgress(current);
 
	// Next button click action
	function validateEmail(email) {
		var re = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
		return re.test(email);
    }
	btnnext.click(function(){
		
				// start step 1 validation
		var name = $('#firstname').val().trim() +" "+ $('#lastname').val().trim();
		var mobile = $('#mobile').val().trim();
		var email = $('#email').val().trim();
		var pass = $('#password').val().trim();
		var pass1 = $('#password_repeat').val().trim();
		var addr1 = $('#addr1').val().trim();
		var country = $('#country').val().trim();
		var state = $('#state').val().trim();
		if(name==' '){
			$('#firstname').addClass('reg-err').focus();
			//$('#firstname').focus();
			alert('Please Enter Your Name');
			return;
		}
		if(email=='' || !validateEmail(email)){
			$('#email').addClass('reg-err').focus();
			alert('Please Enter Valid Email');
			return;
		}
		if(mobile==''){
			$('#mobile').addClass('reg-err').focus();
			alert('Please Enter Your Mobile Number');
			return;
		}
		if(pass==''){
			$('#password').addClass('reg-err').focus();
			alert('Please Enter Your Pssword');
			return;
		}
		if(pass != pass1){
			$('#password_repeat').addClass('reg-err').focus();
			alert('Password mismatch');
			return;
		}
		if(addr1==''){
			$('#addr1').addClass('reg-err').focus();
			alert('Please Enter Your Address');
			return;
		}
		if(country==''){
			$('#country').addClass('reg-err').focus();
			alert('Please Select Your Country');
			return;
		}
		if(state==''){
			$('#state').addClass('reg-err').focus();
			alert('Please Select Your State');
			return;
		}
		
		if(current < widget.length){
			// Check validation
			if($(".form").valid()){
				widget.show();
				widget.not(':eq('+(current++)+')').hide();
				setProgress(current);
			}
		}
		// end validation
		hideButtons(current);
	})
 
	// Back button click action
	btnback.click(function(){
		if(current > 1){
			current = current - 2;
			if(current < widget.length){
				widget.show();
				widget.not(':eq('+(current++)+')').hide();
				setProgress(current);
			}
		}
		hideButtons(current);
	})
 
	// Submit button click
	btnsubmit.click(function(){
	type = $("input[name='type']:checked").val();
	agree = $("input[name='agree']:checked").val();
	if(agree=='yes'){
		var services = []; var s=0;
		var languages = []; var l=0;
		$("#PairedSelectBox_Services option").each(function(){
				services[s]=$(this).val();
				s++;
		});
		s=0;
		$("#PairedSelectBox_Languages option").each(function(){
				languages[l]=$(this).val();
				l++;
		});
		l=0;
		services = services.toString();
		languages = languages.toString();
		if(type=='Company'){
		 var company = $('#company').val().trim();
		 if(company==''){
			$('#company').addClass('reg-err').focus();
			alert('Please Enter Your Company Name');
			return;
			}
		}
		if(services==''){
		  alert('Kindly Select Services');
		  return;
		}
		if(languages=='English'){
		  alert('Kindly Select Languages');
		  return;
		}
		$('#services').val(services);
		$('#languages').val(languages);
		//alert(agree);
		$('#regform').submit();
	}else{
		alert('Kindly Check Term & Condition');
		return;
	}
		
	});
});
 
// Change progress bar action
setProgress = function(currstep){
	var percent = parseFloat(100 / widget.length) * currstep;
	percent = percent.toFixed();
	$(".progress-bar").css("width",percent+"%").html(percent+"%");		
}
 
// Hide buttons according to the current step
hideButtons = function(current){
	var limit = parseInt(widget.length); 
 
	$(".action").hide();
 
	if(current < limit) btnnext.show();
	if(current > 1) btnback.show();
	if (current == limit) { 
		btnnext.hide(); 
		btnsubmit.show();
	}
}

function getState(cntr,state){
	var request = checkAjax();
	var url = "<?php echo $con->url();?>/newProfile/include/get-state.php?country="+cntr+"&state="+state;
    //alert(url);
	request.onreadystatechange = callFun;    
	request.open('GET',url,true);
	request.send(null);	
	
	function callFun()
	{
		if(request.readyState == 4)
		{
			document.getElementById("state").innerHTML = request.responseText;
		}
		else
		{
			//document.getElementById("state").innerHTML = "<img src='../images/bx_loader.gif'>";
		}
	}
	
}

function removeErr(e){
$(e).removeClass('reg-err');
}

// to allow number only
$(document).ready(function() {
    $(".numeric").keydown(function (e) {
        // Allow: backspace, delete, tab, escape, enter and .
        if ($.inArray(e.keyCode, [46, 8, 9, 27, 13, 110, 190]) !== -1 ||
             // Allow: Ctrl+A, Command+A
            (e.keyCode === 65 && (e.ctrlKey === true || e.metaKey === true)) || 
             // Allow: home, end, left, right, down, up
            (e.keyCode >= 35 && e.keyCode <= 40)) {
                 // let it happen, don't do anything
                 return;
        }
        // Ensure that it is a number and stop the keypress
        if ((e.shiftKey || (e.keyCode < 48 || e.keyCode > 57)) && (e.keyCode < 96 || e.keyCode > 105)) {
            e.preventDefault();
        }
    });
});
</script>
	<!-- Favicons
	================================================== -->
	<link rel="shortcut icon" href="../images/favicons/favicon.ico">
	<link rel="apple-touch-icon" sizes="120x120" href="<?php echo $con->url();?>/images/favicons/favicon-120.png">
	<link rel="apple-touch-icon" sizes="152x152" href="<?php echo $con->url();?>/images/favicons/favicon-152.png">
</head>
<body>
	<a href="<?php echo $con->url();?>/postnow/post.php" style="position:fixed; top:220px; float:left; z-index:999;"><img src="../upload/others/post.png"></a>
    <a href="<?php echo $con->url();?>/user-profile/register.php" style="position:fixed; top:200px; right:0; z-index:999;"><img src="../upload/others/enquiry.png"></a>
	
	<div class="site-wrapper">
		<!-- Header -->
			<header class="header header-menu-fullw">

			<div class="header-top">
				<div class="container">
					
					<div class="header-top-right">
						<a href="<?php echo $con->url();?>/log.php"" class="btn btn-sm"><i class="fa fa-sign-in"></i> Login</a><a href="register.php" class="btn btn-sm"><i class="fa fa-unlock"></i> SignUp</a>
						<a href="<?php echo $con->url();?>/postnow/post.php" id="buton" class="btn btn-sm">Post a project</a>
					</div>
				</div>
			</div>
			<div class="header-main">
				<div class="container">
					<!-- Logo -->
					<div class="logo">
						<!--<a href="index.php"><img src="../images/logo.png" alt="Handyman"></a>
						 <h1><a href="index.html"><span>Handy</span>Man</a></h1> -->
					</div>
					<!-- Logo / End -->

					<button type="button" class="navbar-toggle">
						<i class="fa fa-bars"></i>
					</button>

					<!-- Navigation -->
					<nav class="nav-main">
						<div class="nav-main-inner">
							<ul data-breakpoint="992" class="flexnav">
								<li><a href="<?php echo $con->url();?>/index.php">Home</a></li>
								<li><a href="<?php echo $con->url();?>/about.php">About Us</a></li>
								<li><a href="<?php echo $con->url();?>/faqs.php">FAQ's</a></li>
								<li><a href="<?php echo $con->url();?>/services.php">Product & Services</a></li>
								<li><a href="<?php echo $con->url();?>/contact.php">Contacts</a></li>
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
							<h1 style="    font-family: sans-serif;">Welcome to Registration</h1>
						</div>
					</div>
				</div>
			</section>
			<!-- Page Heading / End -->

			<!-- Page Content -->
			<section class="#">
				<div class="container">
					
					<div class="row">
					<section class="page-content">
				<div class="container">
					
					<div class="row">
						<div class="col-md-4">
							<figure class="alignnone">
								<img src="../images/1.jpg" alt="" class="img-circle">
							</figure>
						</div>
						<div class="col-md-7 col-md-offset-1"style="    margin-top: -90px;">
 <div class="loginbox radius"style="
    background-color: #FAFAFA;
">
            <h2 style=" text-align:center;text-shadow:2px 1px 3px #000;"></h2>
            <div class="loginboxinner radius">
                <div class="loginheader">
                    <h4 class="title" style="color:#efbd00;font-family:sans serif;font-size:21px;">Connect with real time client around you.</h4>
                </div><!--loginheader-->

			<div class="loginform">
				<form autocomplete="off" id='regform' method="POST" class="form" action="">
					<div class="step">
					<p>
                            <input type="text" id="firstname" value="<?=$_fname?>" name="_fname" placeholder="First Name" class="radius mini" onkeyup="removeErr(this);" />
                            &nbsp;&nbsp;&nbsp;&nbsp;<input type="text" id="lastname" value="<?=$_lname?>" name="_lname" placeholder="Last Name" class="radius mini"/>
                        </p>
                        <p>
                            <input type="text" id="email" value="<?=$_email?>" name="_email" placeholder="Your Email" class="radius mini" onkeyup="removeErr(this);"/>
							&nbsp;&nbsp;&nbsp;&nbsp;<input type="text" id="mobile" value="<?=$_mob?>" name="_mob" placeholder="Your Mobile" class="radius mini numeric" onkeyup="removeErr(this);"/>
                        </p>
                        <p>
                            <input type="password" id="password" name="_pass" placeholder="Enter Password Minimum 6 Character" class="radius mini" onkeyup="removeErr(this);"/>
							 &nbsp;&nbsp;&nbsp;&nbsp;<input type="password" id="password_repeat" name="_pass1" placeholder="Re Enter Password" class="radius mini" onkeyup="removeErr(this);"/>
                        </p>
						<p>
                            <input type="text" id="addr1" value="<?=$_addr1?>" name="_addr1" placeholder="Address Line 1" class="radius mini" />
							&nbsp;&nbsp;&nbsp;&nbsp;<input type="text" id="addr2" value="<?=$_addr2?>" name="_addr2" placeholder="Address Line 2" class="radius mini" onkeyup="removeErr(this);"/>
                        </p>
						<p>
                            <select name='_country' id='country' class="radius mini select" onChange="getState(this.value,'');" onkeyup="removeErr(this);">
							<option value=''>Select Country</option>
							<?php
								$country = $con->fetch('ta_country');
								while ($cntr = mysql_fetch_assoc($country)) {
								echo " <option value='{$cntr['country_name']}'>{$cntr['country_name']}</option>";
								}
							?>
							</select>
							&nbsp;&nbsp;&nbsp;&nbsp;
							<select name='_state' id='state' class="radius mini select" onkeyup="removeErr(this);">
							<option value=''>Select State</option>
							</select>
                        </p>
					</div>
					<div class="step">
					<p>
					<span style="color:white;font-size:14px;font-weight:bold;">Select User Type : </span> &nbsp;
					<input type="radio" name="type" value="Freelancer" id="radio4" class="css-checkbox userType" checked="checked" />
					<label for="radio4" style="color:white;font-size: 13px;" class="css-label radGroup2">Freelancer</label>&nbsp;&nbsp;
					<input type="radio" name="type" value='Company' id="radio5" class="css-checkbox userType"/>
					<label for="radio5" style="color:white;font-size: 13px;" class="css-label radGroup2">Company</label>
					</p>
					<p>
                            <input type="text" id="company" value="<?=$_company?>" name="_company" style="padding: 5px 9px;margin-top: 0px;display:none;" placeholder="Your Company Name" class="radius" onkeyup="removeErr(this);"/>
                        </p>
					<div style="height:186px;">
					<p style="color: white;font-weight:bold;">Select Services</p>
					<select size=8 id="MasterSelectBox_Services" multiple style="min-width: 245px !important;float:left;margin-left:5%;">
					<?php
							$lng = $con->fetch('services');
							while ($lang = mysql_fetch_assoc($lng)) {
							echo " <option value='{$lang['service']}'>{$lang['service']}</option>";
							}
					?>
					</select>
					<div style="float:left;margin:10px;">
					<span class='btn-select' id="btnAdd1">></span><br>
					<span class='btn-select' id="btnRemove1"><</span>
					</div>

					<select id="PairedSelectBox_Services" multiple size="8" style="min-width:245px !important;float:left;">
					</select>
			    </div>
				<div style="height:181px;">
				<p style="color: white;font-weight: bold;">Select Languages <span style="color:#fcb7ae;font-size:12px;font-weight:100;">(English is selected default)</span></p>
			  <select size=8 id="MasterSelectBox_Languages" multiple style="min-width:245px !important;float:left;margin-left:5%;">
				<?php
					$lng = $con->fetch('languages order by languages asc');
					while ($lang = mysql_fetch_assoc($lng)) {
					echo " <option value='{$lang['languages']}' ";
					if($lang['languages']=='English'){ echo "disabled"; }
					echo" >{$lang['languages']}</option>";
					}
				?>
                                                
		    </select>
			<div style="float:left;margin:10px;">
			<span class='btn-select' id="btnAdd">></span><br>
					<span class='btn-select' id="btnRemove"><</span>
			</div>

			<select id="PairedSelectBox_Languages" multiple  size="8" style="min-width:245px !important;float:left;">
			<option disabled>English</option>
</select>
				</div>
				<textarea style='display:none;' id='languages' name='_languages'></textarea>
				<textarea style='display:none;' id='services' name='_services'></textarea>
				<p>
		<input type="checkbox" value='yes' name="agree" style="width:inherit;" required />
		<a id="modal_trigger2" href="#modal2" style="font-size: 13px;"><strong><u>I agree to these terms & conditions</u></strong></a>
		</p>
				</div>
					<button type="button" class="action back">Back</button>
					<button type="button" class="action next">Next</button>
					<button type="button" class="action submit">Submit</button>	
				</form>
			</div><!--loginform-->
	
	

	<!-- CSS -->
	
	
	
	<!-- End Page Content -->
	</section>
			</div>
			</div>
			<!-- Page Content / End -->
<?php include 'termncond.php';?>


			<?php include "footer.php"; ?>