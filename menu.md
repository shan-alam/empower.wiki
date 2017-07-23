<!-- use for imagefile upload -->
<style>
.container {
position:relative;
overflow:hidden;
width:170px; float:left;margin-top:1px;margin-left:21%;clear:both;
}
.container .textbox {
width:170px;
height:50px;
position:absolute;
top:120px;
left:0;
margin-top:180px;
background-color: rgba(0,0,0,0.75);
}
.container:hover .textbox {
margin-top:0;
}
.text {
padding-top: -50px;
color:#FFF;
margin-top:5px;
text-align:center;
line-height:20px;
font-size:13px;
font-weight:bold;

}
.textbox {
-webkit-transition: all 0.3s ease;
transition: all 0.3s ease;
}

.preview
{
width:200px;
border:solid 1px #dedede;
padding:2px;
position:absolute;
margin-left: -50%;
}
.acc-status{
    z-index:500;
    position: absolute;
    margin: 5% 0% 0% 34%;
    font-family: cursive;
    font-size: 13px;
    //border: 1px solid #005b8a;
    //padding: 1px;
    //border-radius: 8px;
}
</style>
<style>
.tooltip {
    position: relative;
    display: inline-block;
    border-bottom: 1px dotted black;
}

.tooltip .tooltiptext {
    visibility: hidden;
    width: 200px;
    background-color: black;
    color: #fff;
    text-align: center;
    border-radius: 6px;
    padding: 5px 0;
    
    /* Position the tooltip */
    position: absolute;
    z-index: 1;
    top: -5px;
    left: 105%;
}

.tooltip:hover .tooltiptext {
    visibility: visible;
}
</style>
<script type="text/javascript" src="js/jquery.form.js"></script>
<script type="text/javascript" >
       $(document).ready(function() { 
            $('#photoimg').live('change', function(){
			           $("#preview").html('');
					  // $('#pre-img').hide();
			    $("#preview").html('<img src="../images/bx_loader.gif" alt="Uploading...."/>');
			$("#imageform").ajaxForm({
						target: '#preview'
		}).submit();
			});
        }); 
</script>
<!-- Navbar -->
<link rel="stylesheet" href="../pages/css/fonts/font-awesome/css/font-awesome.css">
<script src="js/waterbubble.js"></script>
    <?php
    $disp='none';
    $acc='';
    $ver="<img src='images/check.png' style='width: 42px; float: right; margin-top: 17%;margin-right: 9%;'>";
	// checking payment Status
	if($res['status']==1){
	if($res['Listing']=="Paid User"){
		if($res['PaymentStatus']=='1'){
		  $svc="<span style='padding-left: 5px; color: green; font-weight: bold;' href=javascript:void()>ACTIVE</span>";
		}else{
		  $svc="<span class='tooltip' style='padding-left: 5px; color: red; font-weight: bold;'>INACTIVE (?) <span class='tooltiptext'>Kindly select your packages at <a href='getPackage.php'>PAYMENT & PACKAGES</a> section.<br>
	            Kindly insure if you have made the payment for selected packages?<br> If yes, kindly lodge your complaint at <a href='../contact.php'>Contact Us</a>
                </span> </span>";
		}
	}else{
        $svc="<a class='tooltip' style='padding-left: 5px; color: green; font-weight: bold;'>ACTIVE (?)</a>";
	}
	}else{
		$svc="<span class='tooltip' style='padding-left: 5px; color: red; font-weight: bold;'>INACTIVE (?) <span class='tooltiptext'>Kindly select your packages at <a href='getPackage.php'>PAYMENT & PACKAGES</a> section.<br>
	            Kindly insure if you have made the payment for selected packages?<br> If yes, kindly lodge your complaint at <a href='../contact.php'>Contact Us</a>
                </span> </span>";
	}
    if($res['status']==0){
	     $accstatus = 'INACTIVE';
		 $acccolor = 'red';
        $acc="<a style='padding-left: 5px; color: red; font-weight: bold;'>INACTIVE</a>";
    }
	    if($res['status']==1){
		$accstatus = 'ACTIVE';
		 $acccolor = 'green';
        $acc="<a style='padding-left: 5px; color: green; font-weight: bold;'>ACTIVE</a>";
    }
	    if($res['status']==2){
		$accstatus = 'WAITING';
		$acccolor = 'rgb(237, 133, 16)';
        $acc=" <a style='padding-left: 5px; color: rgb(237, 133, 16); font-weight: bold;'>WAITING</a>";
    }
    if($res['EmailStatus']!=1){
        $ver="<a href='../mail/reg-confirm.php?email={$res['Email']} &chk=1' style='float:right;margin-top: 18.5%;color: red;margin-right: 5%;'>Verify now</a>";
    }
	
	// for promotion and share
	$promotion = "<p style='font-size:13px;color:#005b8a;' class='w3-border w3-padding-large w3-padding-32 w3-center'>
	   <a href='packageDetails.php'>Click here </a>to get MAJORITY Business lead on rolling basis among other similar members! You can opt for premium package to get maximum Business Leads!
	   </p>";
	$share = "<p class='w3-border w3-padding-large w3-padding-32 w3-center'>
	  <span style='color:#005b8a;font-size:13px;'>Share your profile by sharing this link to social media</span>
	  <input style='width:100%;font-size: 13px;' disabled id='share_profile' value='http://localhost/shahnawaz/dummyProject'>
	  </p>";
    ?>
<div class="w3-top">
  <div class="w3-bar w3-theme w3-top w3-left-align w3-large">
    <a class="w3-bar-item w3-button w3-right w3-hide-large w3-hover-white w3-large w3-theme-l1" href="javascript:void(0)" onclick="w3_open()"><i class="fa fa-bars"></i></a>
    <a href="#" style="margin: 0px 3% 0% 0px;border: none !important;" class="w3-button w3-theme-l1"><!--<img src="../images/logo.png">--></a> 
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">About</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">Values</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">News</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">Contact</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hide-medium w3-hover-white">Clients</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hide-medium w3-hover-white">Partners</a>
	<span style='float:right; margin:1% 1% 0% 0%;'>
	<!--<a href='' style='font-family:serif;text-decoration:none;'>Shahnawaz Alam</a>-->
	<a class='btn' href="../log.php"><i style='color:orange;' class="fa fa-sign-out"></i> Logout</a>
	</span>
  </div>
  <div class='acc-status'>Account Status:<?=$acc?> | Service Status:<?=$svc?> </div>
</div>


<!-- Sidebar -->
<nav class="w3-sidebar w3-bar-block w3-collapse w3-large w3-theme-l5 w3-animate-left" style="z-index:3;width:250px;margin-top:92px;" id="mySidebar">
  <a href="javascript:void(0)" onclick="w3_close()" class="w3-right w3-xlarge w3-padding-large w3-hover-black w3-hide-large" title="Close Menu">
    <i class="fa fa-remove"></i>
  </a>
  <!-- <h4 class="w3-bar-item"><b>Menu</b></h4> -->
  <a class="w3-bar-item w3-button w3-hover-black <?php if($menu=='leads') echo 'menu-selected'; ?>" href="leads.php">Lead For You</a>
  <a class="w3-bar-item w3-button w3-hover-black <?php if($menu=='profile') echo 'menu-selected'; ?>" href="index.php">View & Update Profile</a>
  <a class="w3-bar-item w3-button w3-hover-black <?php if($menu=='services') echo 'menu-selected'; ?>" href="services.php">Language & Services</a>
  <a class="w3-bar-item w3-button w3-hover-black <?php if($menu=='package') echo 'menu-selected'; ?>" href="packageDetails.php">Available Packages</a>
  <a class="w3-bar-item w3-button w3-hover-black <?php if($menu=='changePassword') echo 'menu-selected'; ?>" href="change_password.php">Change Password</a>
</nav>

<!-- Overlay effect when opening sidebar on small screens -->
<div class="w3-overlay w3-hide-large" onclick="w3_close()" style="cursor:pointer" title="close side menu" id="myOverlay"></div>