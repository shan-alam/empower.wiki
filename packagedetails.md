  <!DOCTYPE html>
<?php include 'include/start.php';?>
<html>
<title>TranslatorsAssociation.in</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="css/style.css">
<link rel="stylesheet" href="css/color.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js" type="text/javascript"></script>
<style>
html,body,h1,h2,h3,h4,h5,h6 {font-family: "Roboto", sans-serif}
</style>
<body>

<?php 
$menu='package';
include "include/menu.php"; ?>

<!-- Main content: shift it to the right by 250 pixels when the sidebar is visible -->
<div class="w3-main" style="margin-left:250px">
<?php
 if($res['PaymentStatus']== 1){
                                    $pstatus = 'Activated';
                                    $pclr='green';
                                }elseif($res['PaymentStatus']== 0){
                                    $pstatus="Deactived";
                                    $pclr='red';
                                }  else {
                                    $pstatus="Waiting";
                                    $pclr='#ED8510';
                                    
}
?>

    <div class="w3-row w3-padding-64" style="padding-bottom:0px !important;">
    <div class="w3-twothird w3-container">
	  <h1 class="w3-text-teal">Account Details</h1>
      <table class="rwd-table">
	   <tr>
    <td class='td-title'>Status :</td>
    <td class='td-content'><span style="color:<?=$acccolor?>;"><strong><?=$accstatus?></strong></span> </td>		
   </tr>
  <tr>
    <td class='td-title'>Membership</td>
	<td class='td-content'><?=$res['Listing']?></td>
    
  </tr>
  <tr>
    <td class='td-title'>User type :</td>
    <td class='td-content'><span><?=$res['UserType']?></span> 
	</td>		
   
  </tr>
  <tr>
    <td class='td-title'>Registration Date:</td>
    <td><?=$res['CreationTime']?></td>
  </tr>
	</table>
    </div>
    <div class="w3-third w3-container w3-center">
      <!--<p class="w3-border w3-padding-large w3-padding-64 w3-center">AD</p>-->
	  <canvas id="demo"></canvas><br/>
	  <span style="font-size: 12px;font-family:cursive;color: #f57900;">Complete your profile to get more lead</span>
    </div>
  </div>
  
  <div class="w3-row" style="padding-bottom:10px !important;">
    <div class="w3-twothird w3-container">
	  <h1 class="w3-text-teal">Package Details</h1>
	  <span style="font-size: 12px;font-family:cursive;color:#9c27b0;">Get MAJORITY Business lead on rolling basis among other similar members!
	  You can opt for premium package to get maximum Business Leads!</span>
      <table class="rwd-table">
	  <tr>
    <td class='td-title'>Package :</td>
    <td class='td-content'><?php if($res['PaymentStatus']== 0){echo "<strong>General Pack</strong>";}else{echo "<strong>General Pack</strong>";}?></td>		
   </tr>
	   <tr>
    <td class='td-title'>Status :</td>
    <td class='td-content'><span style="color:<?=$pclr?>;"><strong><?=$pstatus?></strong></span> &nbsp; &nbsp; <?php
 if($res['PaymentStatus']== 0){echo"<a href='getPackage.php' style='color:#2196f3;font-size:12px;text-decoration:none;'>Click here to get this pack.</a>";}?></td>		
   </tr>
  <tr>
    <td class='td-title'>Activation Date:</td>
	<td><?php 
	$date=date_create($res['PackageEnd']);
//date_sub($date,date_interval_create_from_date_string("1 years"));
if($res['PaymentStatus']==1){echo date_format($date,"Y-m-d");}else{echo "Not Started";}

	?></td>
    
  </tr>
  <tr>
    <td class='td-title'>Deactivation Date:</td>
	<td class='td-content'><?php if($res['PaymentStatus']==1){echo $res['PackageEnd'];}else{echo "Not Started";}?></td>
    
  </tr>
	</table>
    </div>
    <div class="w3-third w3-container">
      <?=$share?>
    </div>
  </div>
  
  <div class="w3-row" style="padding-bottom:10px !important;">
    <div class="w3-twothird w3-container">
     	  <h1 class="w3-text-teal">Banner Details</h1>
		  <span style="font-size:12px;font-family:cursive;color:#9c27b0;">Promote your Business globally & redirect your client directly to your website via clickable Banner link. 
		  Get visible to million of Clients on Home Pages and Posting Pages</span>
      <table class="rwd-table">
  <tr>
  <?php if($res['BannerService']==1){$bclr="green";}else{$bclr="red";}?>
    <td class='td-title'> Status:</td>
    <td class='td-content'><span style="color:<?=$bclr?>;"><strong><?php if($res['BannerService']==1){echo "Activated";}else{echo "Deactived";}?></strong></span> &nbsp; &nbsp; <?php
 if($res['BannerService']== 0){echo"<a href='getPackage.php' style='color:#2196f3;font-size:12px;text-decoration:none;'>Click here to get this pack.</a>";}?></td>
  </tr>
  <tr>
    <td class='td-title'>Activation Date:</td>
	<td>
	<?php
    $date=date_create($res['BannerEnd']);
    date_sub($date,date_interval_create_from_date_string("1 years"));
	if($res['BannerService']==1){echo date_format($date,"Y-m-d");}else{echo "Not Started";}?>
	</td>
    
  </tr>
  <tr>
    <td class='td-title'>Deactivation Date:</td>
	<td class='td-content'><?php if($res['BannerService']==1){echo $res['BannerEnd'];}else{echo "Not Started";}?>
	</td>
    
  </tr>
	</table>
	</div>
    <div class="w3-third w3-container">
      <?=$promotion?>
    </div>
  </div>
<?php
$tnd=$con->fetch("user_tender WHERE uid='{$_SESSION['id']}' AND status=1");
$td=mysql_fetch_assoc($tnd);
$tflg=0;
if($td['tid'] != ''){$tflg=1;}
if($td['status']==1){
	$clr="green";
	$status="Activated";
	
}else{
	$clr="red";
	$status="Deactived";
}
?>
  <div class="w3-row">
    <div class="w3-twothird w3-container">
           	  <h1 class="w3-text-teal">Tender Subscription</h1>
			  <span style="font-size: 12px;font-family:cursive;color:#9c27b0;">Get Government Tender information directly in you mail box.<a style='color:red;'>(CURRENTLY UNAVALABLE)</a></span>
      <table class="rwd-table">
	  <tr>
		<td class='td-title'> Status:</td>
		<td class='td-content'><span style="color:<?=$clr?>;"><strong><?=$status?></strong></span> &nbsp; &nbsp; <?php
 if($tflg== 0){/*echo"<a href='getPackage.php' style='color:#2196f3;font-size:12px;text-decoration:none;'>Click here to get this pack.</a>";*/}?></td>		
	   
	  </tr>
	  <tr>
		<td class='td-title'>Activation Date:</td>
		<td class='td-content'><?php if($tflg==1){echo $td['ActivationDate'];}else{echo "Not Started";}?></</td>
		
	  </tr>
	  <tr>
		<td class='td-title'>Deactivation Date:</td>
		<td class='td-content'><?php if($tflg==1){echo $td['EndDate'];}else{echo "Not Started";}?></td>
		
	  </tr>
	</table>
	</div>
    <div class="w3-third w3-container">
      <p class="w3-border w3-padding-large w3-padding-32 w3-center">AD</p>
    </div>
  </div>
  
  <div class="w3-row w3-padding-32">
    <div class="w3-twothird w3-container">
     	  <h1 class="w3-text-teal">Available Premium Packs</h1>
		  <span style="font-size: 12px;font-family:cursive;color:#9c27b0;">1. Get 25% of all Business leads within particular region and selected language! 
		  You can opt for 100% and 50% to increase your business lead! Check for availability.<br/>
		  2. Get 50% of all Business leads within particular region and selected language! You can opt for 100% to get all Business leads within particular region and selected language! 
		  Check for availability.<br/>
		  3. Get ALL Business leads within particular region and selected language! You can opt for more region or languages to maximize Business Leads! Check for availability.</span>
	  <?php
	    $premium = $con->findByQuery("SELECT * FROM user_premium WHERE UserId='{$res['id']}'");
		$prm = mysql_fetch_assoc($premium);
		if(empty($prm)){
	  ?>
	   <table border=1 style="border-collapse:collapse; border:1px; width: 70%;">
	  <tr>
		<td align=center style='color:red;font-size:14px;'>
		<strong>No Data</strong><br/><a href='getPackage.php' style='color:#2196f3;font-size:12px;text-decoration:none;'>Click here to get this pack.</a>
		</td>
	  </tr>
	  </table>
	  <?php 
		}else{
	  ?>
	   <table border=1 style="border-collapse:collapse; border:1px; width: 100%;">
	   <tr>
                            <th>S No.</th>
                            <th>Package</th>
                            <th>Country</th>
                            <th>State</th>
                            <th>Language</th>
                            <th>Service</th>
                            <th>Status</th>
                            <th>Start Date</th>
                            <th>End Date</th>
                            <th>Action</th>
                            </tr>
                            <?php
                            $ctr=0;
                            while ($prm = mysql_fetch_assoc($premium)){
                                if($prm['Status']== 1){
                                    $status = 'Activated';
                                    $clr='green';
                                }
                                if($prm['Status']== 0)
                                {
                                    $status="Deactivated";
                                    $clr='red';
                                }
                                if($prm['Status']== 2)
                                {
                                    $status="Waiting";
                                    $clr='orange';
                                }
                                $ctr++;
                                echo "<tr><td>$ctr</td>"
                                        . "<td>{$prm['PremiumPackage']}</td>"
                                        . "<td>{$prm['Country']}</td>"
                                        . "<td>{$prm['State']}</td>"
                                        . "<td>{$prm['Language']}</td>"
                                        . "<td>{$prm['Category']}</td>"
                                        . "<td><p style='color:$clr;'>$status</p></td>"
                                        . "<td>{$prm['ActivationDate']}</td>"
                                        . "<td>{$prm['EndDate']}</td>"
                                        . "<td><a class='renew' href='renew.php?id={$prm['id']}&prm={$prm['PremiumPackage']}' ";
                                        if($prm['Status']==1){
                                            echo "style='pointer-events: none; cursor: default; background: rgb(135, 127, 127) none repeat scroll 0% 0%;'";
                                        }
                                        echo ">Renew</a></td></tr>";
                            }
                            ?>
	</table>
	<?php } ?>
	</div>
  </div>
 <?php include "include/footer.php";?>

<!-- END MAIN -->
</div>

<script>
// Get the Sidebar
var mySidebar = document.getElementById("mySidebar");

// Get the DIV with overlay effect
var overlayBg = document.getElementById("myOverlay");

// Toggle between showing and hiding the sidebar, and add overlay effect
function w3_open() {
    if (mySidebar.style.display === 'block') {
        mySidebar.style.display = 'none';
        overlayBg.style.display = "none";
    } else {
        mySidebar.style.display = 'block';
        overlayBg.style.display = "block";
    }
}

// Close the sidebar with the close button
function w3_close() {
    mySidebar.style.display = "none";
    overlayBg.style.display = "none";
}
</script>

</body>
</html>
