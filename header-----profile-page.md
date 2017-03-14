<style>
    a:link {
    text-decoration: none;
}
</style>
<?php
session_start();
//Use for admin view.
if(isset($_GET['id']) && !empty($_SESSION['UserA'])){ 
    $id = $_GET['id'];
    $_SESSION['UserId']=$id;
}

if(empty($_SESSION['UserId'])){
    echo"<script>window.location='../../log.php'</script>";
}
                $result = $con->findByQuery("SELECT * FROM register WHERE Email = '{$_SESSION['UserId']}'");
                $res = mysql_fetch_assoc($result);
                $_SESSION['id']= $res['id'];
                ?>

<!-- use for imagefile upload -->
<script type="text/javascript" src="../scripts/jquery.min.js"></script>
<script type="text/javascript" src="../scripts/jquery.form.js"></script>

<script type="text/javascript" >
 $(document).ready(function() { 
		
            $('#photoimg').live('change', function()			{ 
			           $("#preview").html('');
			    $("#preview").html('<img src="../loader.gif" alt="Uploading...."/>');
			$("#imageform").ajaxForm({
						target: '#preview'
		}).submit();
		
			});
            
            $('#cv').live('change', function()			{ 
			           $("#cvp").html('');
			    $("#cvp").html('<img src="../loader.gif" alt="Uploading...."/>');
			$("#cvform").ajaxForm({
						target: '#cvp'
		}).submit();
		
			});
        }); 
</script>
<link rel="stylesheet" type="text/css" href="../../reveal/reveal.css" media="screen">
        <script type="text/javascript" src="../../reveal/jquery.reveal.js"></script>
<link rel='stylesheet' type="text/css" href='template1/button.css'/>
<style>
    .preview
{
width:200px;
border:solid 1px #dedede;
padding:10px;
}
#preview
{
color:#cc0000;
font-size:12px;
}

.status_notify{
	background-color: beige;
    font-size: 12px;
    text-align: center;
    width: 28%;
    font-style: oblique;
    border-radius: 6px;
    float: right;
    margin: 0px 113px;
    display: none;
    position: relative;
}

</style>
<script>
function showstatus(v){
	//alert("hello");
	if(v==1){
		$(".status_notify").css("display","block");
	}
	if(v==2){
		$(".status_notify").css("display","none");
	}
}
</script>
<div id="wrapper">
         <div class="mini-header">
              <img src="images/logo.png"> 
              <div class="logoutbtn" style="margin-right:2%; width:22%;"><a href="update-profile.php"><?php if($res['UserType']=='Company'){
			  echo $res['CompanyName'];}else{
				  echo $res['Name'];
			  }?></a> &nbsp; &nbsp;<a href="../logout.php"><input type="button" value="Log Out" class="btn"></a></div> 
               <div class="menu">
                   <ul>
                   <a href="../../index.php"><li>Home</li></a>
                   <a href="../../about.php"><li>About Us</li></a>
                   <a href="../../faqs.php"><li>FAQs</li></a>
                   <a href="../../services.php"><li>Product & Services</li></a>
                   <a href="../../contact.php"><li>Contact Us</li></a>
                   </ul>
                   </div>
              
         </div>
	<div class="header">
        
        <div class="container">
                                    <div id='preview' style="z-index:500;"></div>
                                        <a href="#">
                                            <img <?php
                                            $image = $res['UploadPicture'];
                        if ($image != '') {
                            echo "src='../images/{$image}'";
                        } else {
                            echo "src='images/1.jpg'";
                        }
                        ?> height="170" width="170" alt="">
                                           <form id="imageform" method="post" enctype="multipart/form-data" action='../ajaximage.php'>
                                            <div class="textbox">
                                                <p class="text"><input type="file" src="images/camera-icon.png" name="photoimg" id="photoimg" alt="" style="float:left;margin-left:25px;margin-top:10px;"></p>
                                                <input type="hidden" value="1" name="check">
                                                <input type="hidden" value="<?=$image;?>" name="oldimg">
                                            </div></form></a>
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
    <?php
    $disp='none';
    $acc='';
    $ver="<img src='images/check.png' style='width: 42px; float: right; margin-top: 17%;margin-right: 9%;'>";
	// checking payment Status
	if($res['status']==1){
	if($res['Listing']=="Paid User"){
		if($res['PaymentStatus']=='1'){
		  $svc="<a style='padding-left: 5px; color: green; font-weight: bold;' href=javascript:void()>ACTIVE</a>";
		}else{
		  $svc="<a class='srvmsg' style='padding-left: 5px; color: red; font-weight: bold;' onMouseOver='showstatus(1)' onMouseOut='showstatus(2)' href=javascript:void()>INACTIVE  (?)</a>";
		}
	}else{
        $svc="<a style='padding-left: 5px; color: green; font-weight: bold;' href=javascript:void()>ACTIVE  (?)</a>";
	}
	}else{
		$svc="<a class='srvmsg' style='padding-left: 5px; color: red; font-weight: bold;' onMouseOver='showstatus(1)' onMouseOut='showstatus(2)' href=javascript:void()>INACTIVE  (?)</a>";
	}
    if($res['status']==0){
        $acc="<a style='padding-left: 5px; color: red; font-weight: bold;' href=javascript:void()>INACTIVE</a>";
    }
	    if($res['status']==1){
        $acc="<a style='padding-left: 5px; color: green; font-weight: bold;' href=javascript:void()>ACTIVE</a>";
    }
	    if($res['status']==2){
        $acc=" <a style='padding-left: 5px; color: rgb(237, 133, 16); font-weight: bold;' href=javascript:void()>WAITING</a>";
    }
    if($res['EmailStatus']!=1){
        $ver="<a href='../mail/reg-confirm.php?email={$res['Email']} &chk=1' style='float:right;margin-top: 18.5%;color: red;margin-right: 5%;'>Verify now</a>";
    }
    ?>
    <div style='position: absolute; height: auto; text-align: center; width: 370px; margin-left: 7%; color: #000;'>
      <p style="padding:4px;color:#ed8810;">Share your profile:</p><span style='color:#00669a;font-size:13px;' href='javascript:void(0);'>http://localhost/dummyProject/profile.php?id=<?=(111111+$res['id'])?></span>
	  
    </div>
	<div style='display: block; border: 1px solid rgb(23, 93, 255); background: rgba(191, 243, 223, 0.7) none repeat scroll 0% 0%; box-shadow: 2px 2px 2px rgb(179, 179, 179); border-radius: 6px; position: absolute; font-size: 14px; height: auto; text-align: center; width: 436px; margin-left: 35%; color: #000;'>
       Account Status:<?=$acc;?> | Service Status:<?=$svc;?>
    </div>
	<div class="status_notify" onMouseOver='showstatus(1)' onMouseOut='showstatus(2)'>Kindly select your packages at <a href="package-details.php">PAYMENT & PACKAGES</a> section.<br>
	Kindly insure if you have made the payment for selected packages?<br> If yes, kindly lodge your complaint at <a href="../../contact.php">Contact Us</a></div>
    
<a href="#" data-reveal-id="myModal" class="myButton pos" style="margin-right:-20px; padding:2px;">Contact Us</a>