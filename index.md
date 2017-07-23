<!DOCTYPE html>
<?php include 'include/start.php';
function tz_list() {
  $zones_array = array();
  $timestamp = time();
  foreach(timezone_identifiers_list() as $key => $zone) {
    date_default_timezone_set($zone);
    $zones_array[$key]['zone'] = $zone;
    $zones_array[$key]['diff_from_GMT'] = 'UTC/GMT ' . date('P', $timestamp);
  }
  return $zones_array;
}
?>
<html>
<title>TranslatorsAssociation.in</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="css/style.css">
<link rel="stylesheet" href="css/color.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js" type="text/javascript"></script>
<script type="text/javascript" src="js/jquery.min.js"></script>
<script src="js/ajax.js" type="text/javascript"></script>
<style>
html,body,h1,h2,h3,h4,h5,h6 {font-family: "Roboto", sans-serif}
</style>
<script>
$(document).ready(function(){
getState('<?=$res['Country'];?>','<?=$res['State'];?>');
});
function editRecord(id){
    $("#i_"+id).hide();
	$("#b_"+id).show();
	$('#'+id).attr('disabled',false);
	$('#'+id).focus();
	$('#'+id).removeClass('td-input');
	$('#'+id).addClass('td-input-e');
}
function editAddr(id,action){
   if(action==1){
		$("#span_"+id).hide();
		$("#tab_"+id).show();
		$("#i_"+id).hide();
		$("#b_"+id).show();
	}else{
	    var val;
		val = $('#addr1').val()+', '+$('#addr2').val()+', '+$('#state').val()+', '+$('#country').val()+', '+$('#pincode').val();
		if($('#addr1').val().trim()==''){
		  alert('Please enter your address');
		  return false;
		}
		if($('#addr2').val().trim()==''){
		  alert('Please enter your address');
		  return false;
		}
		if($('#country').val().trim()==''){
		  alert('Please enter your country');
		  return false;
		}
		if($('#state').val().trim()==''){
		  alert('Please enter your state');
		  return false;
		}
		if($('#pincode').val().trim()==''){
		  alert('Please enter your pincode');
		  return false;
		}
	    $("#span_"+id).html(val);
		$("#span_"+id).show();
		$("#tab_"+id).hide();
		$("#b_"+id).hide();
		$("#i_"+id).show();
		var dataString = 'addr1='+ $('#addr1').val() +'&addr2='+$('#addr2').val() +'&state='+ $('#state').val()+'&country='+ $('#country').val()+'&pincode='+ $('#pincode').val()+'&id='+ $("#emp_id").val()+'&tz='+$("#timezone").val();
		$.ajax({
		type: "POST",
		url: "tab-edit-ajax.php",
		data: dataString,
		cache: false,
		success: function(html)
		{
		
		}
		});
		
	}
}
function hidebtn(id){
    var val=$("#"+id).val();
    var field =id;
	var mandatory = $("#"+id).attr('required');
	var eid = $("#emp_id").val();
	if(mandatory && val.trim()==''){
	  alert('Please enter your name');
	  return false;
	}
	$("#b_"+id).hide();
		$("#i_"+id).show();
		$('#'+id).attr('disabled',true);
		$('#'+id).removeClass('td-input-e');
		$('#'+id).addClass('td-input');
    var dataString = 'id='+ eid +'&val='+val +'&field='+ field;
	//alert(dataString);
		$.ajax({
		type: "POST",
		url: "tab-edit-ajax.php",
		data: dataString,
		cache: false,
		success: function(html)
		{
		
		}
		});
	
}

function getState(cntr,state){
	var request = checkAjax();
	//var duration = document.getElementById('p_duration').value;
	var url = "include/get-state.php?country="+cntr+"&state="+state;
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
<body>

<?php 
$menu = 'profile';
include "include/menu.php"; ?>

<!-- Main content: shift it to the right by 250 pixels when the sidebar is visible -->
<div class="w3-main" style="margin-left:250px">

  <div class="w3-row w3-padding-64">
    <div class="w3-twothird w3-container">
	  <h1 class="w3-text-teal">Personal Info</h1>
	  <input class='td-input' id="emp_id" type=hidden value="<?=$res['id'];?>">
      <table class="rwd-table">
	  <tr>
		<td class='td-title'>Name</td>
		<td class='td-content'><input class='td-input' id="Name" disabled type=text name="Name" value="<?=$res['Name'];?>" required=true></td>
		<td><img class='img-edit' style="display:none;" id="b_Name" title='Save' onclick="hidebtn('Name');" src='save.png'/><img class='img-edit' id="i_Name" title='Edit' onclick="editRecord('Name');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Email</td>
		<td class='td-content'><input class='td-input' id="Email" disabled type=text name="email" value="<?=$res['Email'];?>" required=true></td>
		<td><!--<img class='img-edit' style="display:none;" id="b_Email" title='Save' onclick="hidebtn('Email');" src='save.png'/><img class='img-edit' id="i_Email" title='Edit' onclick="editRecord('Email');" src='edit.png'/> --></td>
	  </tr>
	  <tr>
		<td class='td-title'>Mobile No.</td>
		<td class='td-content'><input class='td-input numeric' disabled type=text id="Mobile" name="Mobile" value="<?=$res['Mobile'];?>" required=true></td>
		<td><img class='img-edit' style="display:none;" id="b_Mobile" title='Edit' onclick="hidebtn('Mobile');" src='save.png'/><img class='img-edit' id="i_Mobile" title='Edit' onclick="editRecord('Mobile');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Phone No</td>
		<td class='td-content'><input class='td-input numeric' disabled type=text id='PhoneNo' name="PhoneNo" value="<?=$res['PhoneNo'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_PhoneNo" title='Edit' onclick="hidebtn('PhoneNo');" src='save.png'/><img class='img-edit' id="i_PhoneNo" title='Edit' onclick="editRecord('PhoneNo');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Fax No</td>
		<td class='td-content'><input class='td-input numeric' disabled type=text id='FaxNo' name="FaxNo" value="<?=$res['FaxNo'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_FaxNo" title='Edit' onclick="hidebtn('FaxNo');" src='save.png'/><img class='img-edit' id="i_FaxNo" title='Edit' onclick="editRecord('FaxNo');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Address</td>
		<td class='td-content'>
		   <span id="span_address" style="font-size:14px;"><?=$res['AddressLine1'];?> ,<?=$res['AddressLine2'];?>, <?=$res['State'];?> ,<?=$res['Country'];?>,<?=$res['Pincode'];?></span>
		   <table id="tab_address" style="display:none;">
		   <tr>
		   <td><input class='td-input-e' type=text id='addr1' placeholder='Line 1' name="addr1" value="<?=$res['AddressLine1'];?>" required=true></td>
		   <td><input class='td-input-e' type=text id='addr2' placeholder='Line 2' name="addr2" value="<?=$res['AddressLine2'];?>"></td>
		   </tr>
		   <tr>
		   <td>
		   <select class='td-input-e' id='country' onChange="getState(this.value,'<?=$res['State'];?>')" required=true>
		   <option>Select Country</option>
		   <?php
		   $country = $con->fetch('ta_country');
		   while($cntr = mysql_fetch_assoc($country)){
		    echo "<option ";
			if($cntr['country_name'] == $res['Country']) echo "selected";
			echo " >{$cntr['country_name']}</option>";
		   }
		   ?>
		   </select>
		   </td>
		   <td>
		   <select class='td-input-e' id='state' required=true>
		   <option>Select State</option>
		   </select>
		   </td>
		   </tr>
		   <tr>
		   <td><input class='td-input-e numeric' type=text id='pincode' placeholder='Pincode' name="pincode" value="<?=$res['Pincode'];?>"></td>
		   <td><select class='td-input-e' id='timezone'>
		   <option>Select Timezone</option>
		   <?php foreach(tz_list() as $t) { ?>
          <option value="<?php print $t['zone'] ?>" <?php if($t['zone'] == $res['TimeZone']) echo "selected "; ?>>
         <?php print $t['diff_from_GMT'] . ' - ' . $t['zone'] ?>
          </option>
         <?php } ?>
		   </select></td>
		   </tr>
		   </table>
		   
		</td>
		<td><img class='img-edit' style="display:none;" id="b_address" title='Edit' onclick="editAddr('address',2);" src='save.png'/><img class='img-edit' id="i_address" title='Edit' onclick="editAddr('address',1);" src='edit.png'/> </td>
	  </tr>
	</table>
    </div>
    <div class="w3-third w3-container w3-center">
      <!--<p class="w3-border w3-padding-large w3-padding-64 w3-center">AD</p>-->
	 <div class="container">
                                    <div id='preview' style="z-index:500;"></div>
                                       
                                            <img <?php
                                            $image = $res['UploadPicture'];
                        if ($image != '') {
                            echo "src='images/{$image}'";
                        } else {
                            echo "src='images/1.jpg'";
                        }
                        ?> id='pimg' style='width:170px;height:170px;padding:1px;' alt="">
						<span style="font-size:15px;color:#005b8a;font-weight:bold;"><?php if($res['UserType']=='Company'){
			  echo $res['CompanyName'];}else{
				  echo $res['Name'];
			  }?></span>
			   <a href="javascript:void(0)">
                                           <form id="imageform" method="post" enctype="multipart/form-data" action='ajaximage.php'>
                                            <div class="textbox">
                                                <p class="text">
												<img onclick="$('#photoimg').click();" src="../images/camera-icon.png" >
												<input type="file"  name="photoimg" id="photoimg" alt="" style="display:none;"></p>
                                                <input type="hidden" value="1" name="check">
                                                <input type="hidden" value="<?=$image;?>" name="oldimg">
                                            </div></form></a>
                                    </div>
    </div>
	
  </div>
<?php if($res['UserType']=='Company'){ ?>
  <div class="w3-row">
    <div class="w3-twothird w3-container">
     	  <h1 class="w3-text-teal">Company Details</h1>
      <table class="rwd-table">
	  <tr>
		<td class='td-title'>Company Name</td>
		<td class='td-content'><input class='td-input' id="CompanyName" disabled type=text name="CompanyName" value="<?=$res['CompanyName'];?>" required=true></td>
		<td><img class='img-edit' style="display:none;" id="b_CompanyName" title='Save' onclick="hidebtn('CompanyName');" src='save.png'/><img class='img-edit' id="i_CompanyName" title='Edit' onclick="editRecord('CompanyName');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Website</td>
		<td class='td-content'><input class='td-input' id="Website" disabled type=text name="Website" value="<?=$res['Website'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_Website" title='Save' onclick="hidebtn('Website');" src='save.png'/><img class='img-edit' id="i_Website" title='Edit' onclick="editRecord('Website');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Established In</td>
		<td class='td-content'><select class='td-input' disabled id='EstablishedIn' required=true>
                        <option value=''>select</option>
                        <?php
                        $es = range(1995, 2015);
                        foreach ($es as $est){
                            echo "<option ";
							if($est == $res['EstablishedIn']) echo "selected";
							echo" >$est</option>";
                        }
                        ?>
                    </select></td>
		<td><img class='img-edit' style="display:none;" id="b_EstablishedIn" title='Edit' onclick="hidebtn('EstablishedIn');" src='save.png'/><img class='img-edit' id="i_EstablishedIn" title='Edit' onclick="editRecord('EstablishedIn');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>No. Of Staff</td>
		<td class='td-content'><select class='td-input' disabled id='NoOfStaff'>
                        <option value=''>select</option>
                         <option>1 to 10</option>
                         <option>10 to 20</option>
                         <option>20 to 30</option>
                         <option selected >30 to 40</option>
                         <option>40 to 50</option>
                         <option>50 to 100</option>
						 <option>More than 100</option>
                    </select></td>
		<td><img class='img-edit' style="display:none;" id="b_NoOfStaff" title='Edit' onclick="hidebtn('NoOfStaff');" src='save.png'/><img class='img-edit' id="i_NoOfStaff" title='Edit' onclick="editRecord('NoOfStaff');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Annual Turnover</td>
		<td class='td-content'><input class='td-input' disabled type=text id='AnnualTurnover' name="AnnualTurnover" value="<?=$res['AnnualTurnover'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_AnnualTurnover" title='Edit' onclick="hidebtn('AnnualTurnover');" src='save.png'/><img class='img-edit' id="i_AnnualTurnover" title='Edit' onclick="editRecord('AnnualTurnover');" src='edit.png'/> </td>
	  </tr>
	</table>
	</div>
    <div class="w3-third w3-container">
	   <marquee style="color:#2196f3;"><?=$res['TagLine']?></marquee>
	   <!--<p style='font-size:13px;color:#005b8a;'><a href='packageDetails.php'>Click here </a>to get MAJORITY Business lead on rolling basis among other similar members! You can opt for premium package to get maximum Business Leads!</p>-->
	   <p style='font-size:13px;color:#005b8a;' class="w3-border w3-padding-large w3-padding-32 w3-center">
	   <a href='packageDetails.php'>Click here </a>to get MAJORITY Business lead on rolling basis among other similar members! You can opt for premium package to get maximum Business Leads!
	   </p>
    </div>
  </div>
  <?php } ?>

  <div class="w3-row w3-padding-32">
    <div class="w3-twothird w3-container">
           	  <h1 class="w3-text-teal">Other Details</h1>
      <table class="rwd-table">
	  <tr>
		<td class='td-title'>Tag Line</td>
		<td class='td-content'><input class='td-input' id="TagLine" disabled type=text name="TagLine" value="<?=$res['TagLine'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_TagLine" title='Save' onclick="hidebtn('TagLine');" src='save.png'/><img class='img-edit' id="i_TagLine" title='Edit' onclick="editRecord('TagLine');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Tools Expertise</td>
		<td class='td-content'><input class='td-input' id="ToolsExpertise" disabled type=text name="ToolsExpertise" value="<?=$res['ToolsExpertise'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_ToolsExpertise" title='Save' onclick="hidebtn('ToolsExpertise');" src='save.png'/><img class='img-edit' id="i_ToolsExpertise" title='Edit' onclick="editRecord('ToolsExpertise');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Domain Expertise</td>
		<td class='td-content'><input class='td-input' disabled type=text id='DomainExpertise' name="DomainExpertise" value="<?=$res['DomainExpertise'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_DomainExpertise" title='Edit' onclick="hidebtn('DomainExpertise');" src='save.png'/><img class='img-edit' id="i_DomainExpertise" title='Edit' onclick="editRecord('DomainExpertise');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Work Experience</td>
		<td class='td-content'><input class='td-input' disabled type=text id='WorkExperience' name="WorkExperience" value="<?=$res['WorkExperience'];?>"></td>
		<td><img class='img-edit' style="display:none;" id="b_WorkExperience" title='Edit' onclick="hidebtn('WorkExperience');" src='save.png'/><img class='img-edit' id="i_WorkExperience" title='Edit' onclick="editRecord('WorkExperience');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Certification</td>
		<td class='td-content'><input class='td-input' disabled type=text id='Certification' name="Certification" value="112255"></td>
		<td><img class='img-edit' style="display:none;" id="b_Certification" title='Edit' onclick="hidebtn('Certification');" src='save.png'/><img class='img-edit' id="i_Certification" title='Edit' onclick="editRecord('Certification');" src='edit.png'/> </td>
	  </tr>
	</table>
	</div>
    <div class="w3-third w3-container">
      <p class="w3-border w3-padding-large w3-padding-32 w3-center">
	  <span>Share your profile by sharing this link to social media</span>
	  <input style="width:100%;font-size: 13px;" disabled id='share_profile' value="http://localhost/shahnawaz/dummyProject">
	  </p>
      <!--<p class="w3-border w3-padding-large w3-padding-64 w3-center">AD</p>-->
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
