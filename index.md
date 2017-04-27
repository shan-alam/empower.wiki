<!DOCTYPE html>
<html>
<title>W3.CSS Template</title>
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
<script>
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
		val = 
	    $("#span_"+id).html();
		$("#span_"+id).show();
		$("#tab_"+id).hide();
		$("#b_"+id).hide();
		$("#i_"+id).show();
	}
}
function hidebtn(id){
	$("#b_"+id).hide();
	$("#i_"+id).show();
	$('#'+id).attr('disabled',true);
	$('#'+id).removeClass('td-input-e');
	$('#'+id).addClass('td-input');
}
</script>
<body>

<!-- Navbar -->
<div class="w3-top">
  <div class="w3-bar w3-theme w3-top w3-left-align w3-large">
    <a class="w3-bar-item w3-button w3-right w3-hide-large w3-hover-white w3-large w3-theme-l1" href="javascript:void(0)" onclick="w3_open()"><i class="fa fa-bars"></i></a>
    <a href="#" style="margin: 0px 20% 0% 0px;border: none !important;" class="w3-button w3-theme-l1"><!--<img src="../../images/logo.png"> --></a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">About</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">Values</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">News</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hover-white">Contact</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hide-medium w3-hover-white">Clients</a>
    <a href="#" class="w3-bar-item w3-button w3-hide-small w3-hide-medium w3-hover-white">Partners</a>
  </div>
</div>

<!-- Sidebar -->
<nav class="w3-sidebar w3-bar-block w3-collapse w3-large w3-theme-l5 w3-animate-left" style="z-index:3;width:250px;margin-top:92px;" id="mySidebar">
  <a href="javascript:void(0)" onclick="w3_close()" class="w3-right w3-xlarge w3-padding-large w3-hover-black w3-hide-large" title="Close Menu">
    <i class="fa fa-remove"></i>
  </a>
  <h4 class="w3-bar-item"><b>Menu</b></h4>
  <a class="w3-bar-item w3-button w3-hover-black" href="#">Link</a>
  <a class="w3-bar-item w3-button w3-hover-black" href="#">Link</a>
  <a class="w3-bar-item w3-button w3-hover-black" href="#">Link</a>
  <a class="w3-bar-item w3-button w3-hover-black" href="#">Link</a>
</nav>

<!-- Overlay effect when opening sidebar on small screens -->
<div class="w3-overlay w3-hide-large" onclick="w3_close()" style="cursor:pointer" title="close side menu" id="myOverlay"></div>

<!-- Main content: shift it to the right by 250 pixels when the sidebar is visible -->
<div class="w3-main" style="margin-left:250px">

  <div class="w3-row w3-padding-64">
    <div class="w3-twothird w3-container">
	  <h1 class="w3-text-teal">Personal Info</h1>
      <table class="rwd-table">
	  <tr>
		<td class='td-title'>Name</td>
		<td class='td-content'><input class='td-input' id="Name" disabled type=text name="email" value="shahnawazalam.790@gmail.com"></td>
		<td><img class='img-edit' style="display:none;" id="b_Name" title='Save' onclick="hidebtn('Name');" src='save.png'/><img class='img-edit' id="i_Name" title='Edit' onclick="editRecord('Name');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Email</td>
		<td class='td-content'><input class='td-input' id="Email" disabled type=text name="email" value="shahnawazalam.790@gmail.com"></td>
		<td><img class='img-edit' style="display:none;" id="b_Email" title='Save' onclick="hidebtn('Email');" src='save.png'/><img class='img-edit' id="i_Email" title='Edit' onclick="editRecord('Email');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Mobile No.</td>
		<td class='td-content'><input class='td-input' disabled type=text id="Mobile" name="Mobile" value="9810416265"></td>
		<td><img class='img-edit' style="display:none;" id="b_Mobile" title='Edit' onclick="hidebtn('Mobile');" src='save.png'/><img class='img-edit' id="i_Mobile" title='Edit' onclick="editRecord('Mobile');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Phone No</td>
		<td class='td-content'><input class='td-input' disabled type=text id='PhoneNo' name="PhoneNo" value="8528424821"></td>
		<td><img class='img-edit' style="display:none;" id="b_PhoneNo" title='Edit' onclick="hidebtn('PhoneNo');" src='save.png'/><img class='img-edit' id="i_PhoneNo" title='Edit' onclick="editRecord('PhoneNo');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Fax No</td>
		<td class='td-content'><input class='td-input' disabled type=text id='FaxNo' name="FaxNo" value="112255"></td>
		<td><img class='img-edit' style="display:none;" id="b_FaxNo" title='Edit' onclick="hidebtn('FaxNo');" src='save.png'/><img class='img-edit' id="i_FaxNo" title='Edit' onclick="editRecord('FaxNo');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Address</td>
		<td class='td-content'>
		   <span id="span_address" style="font-size:14px;">H-19/19 ,Batla house, Okhla ,New Delhi</span>
		   <table id="tab_address" style="display:none;">
		   <tr>
		   <td><input class='td-input-e' type=text id='FaxNo' placeholder='Line 1' name="FaxNo" value="H-19/19"></td>
		   <td><input class='td-input-e' type=text id='FaxNo' placeholder='Line 2' name="FaxNo" value="Batla house, Okhla"></td>
		   </tr>
		   <tr>
		   <td>
		   <select class='td-input-e'>
		   <option>Select Country</option>
		   </select>
		   </td>
		   <td>
		   <select class='td-input-e'>
		   <option>Select State</option>
		   </select>
		   </td>
		   </tr>
		   <tr>
		   <td><input class='td-input-e' type=text id='FaxNo' placeholder='Pincode' name="FaxNo" value="112255"></td>
		   <td><select class='td-input-e'>
		   <option>Select Timezone</option>
		   </select></td>
		   </tr>
		   </table>
		   
		</td>
		<td><img class='img-edit' style="display:none;" id="b_address" title='Edit' onclick="editAddr('address',2);" src='save.png'/><img class='img-edit' id="i_address" title='Edit' onclick="editAddr('address',1);" src='edit.png'/> </td>
	  </tr>
	</table>
    </div>
    <div class="w3-third w3-container">
      <p class="w3-border w3-padding-large w3-padding-64 w3-center">AD</p>
    </div>
  </div>

  <div class="w3-row">
    <div class="w3-twothird w3-container">
     	  <h1 class="w3-text-teal">Company Details</h1>
      <table class="rwd-table">
	  <tr>
		<td class='td-title'>Company Name</td>
		<td class='td-content'><input class='td-input' id="CompanyName" disabled type=text name="CompanyName" value="shahnawazalam.790@gmail.com"></td>
		<td><img class='img-edit' style="display:none;" id="b_CompanyName" title='Save' onclick="hidebtn('CompanyName');" src='save.png'/><img class='img-edit' id="i_CompanyName" title='Edit' onclick="editRecord('CompanyName');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Website</td>
		<td class='td-content'><input class='td-input' id="Website" disabled type=text name="Website" value="shahnawazalam.790@gmail.com"></td>
		<td><img class='img-edit' style="display:none;" id="b_Website" title='Save' onclick="hidebtn('Website');" src='save.png'/><img class='img-edit' id="i_Website" title='Edit' onclick="editRecord('Website');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Established In</td>
		<td class='td-content'><select class='td-input' disabled id='EstablishedIn'>
                        <option value=''>select</option>
                        <?php
                        $es = range(1995, 2015);
                        foreach ($es as $est){
                            echo "<option ";
							if($est == 2001) echo "selected";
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
		<td class='td-content'><input class='td-input' disabled type=text id='AnnualTurnover' name="AnnualTurnover" value="112255"></td>
		<td><img class='img-edit' style="display:none;" id="b_AnnualTurnover" title='Edit' onclick="hidebtn('AnnualTurnover');" src='save.png'/><img class='img-edit' id="i_AnnualTurnover" title='Edit' onclick="editRecord('AnnualTurnover');" src='edit.png'/> </td>
	  </tr>
	</table>
	</div>
    <div class="w3-third w3-container">
      <p class="w3-border w3-padding-large w3-padding-64 w3-center">AD</p>
    </div>
  </div>

  <div class="w3-row w3-padding-64">
    <div class="w3-twothird w3-container">
           	  <h1 class="w3-text-teal">Other Details</h1>
      <table class="rwd-table">
	  <tr>
		<td class='td-title'>Tag Line</td>
		<td class='td-content'><input class='td-input' id="TagLine" disabled type=text name="TagLine" value="shahnawazalam.790@gmail.com"></td>
		<td><img class='img-edit' style="display:none;" id="b_TagLine" title='Save' onclick="hidebtn('TagLine');" src='save.png'/><img class='img-edit' id="i_TagLine" title='Edit' onclick="editRecord('TagLine');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Tools Expertise</td>
		<td class='td-content'><input class='td-input' id="ToolsExpertise" disabled type=text name="ToolsExpertise" value="shahnawazalam.790@gmail.com"></td>
		<td><img class='img-edit' style="display:none;" id="b_ToolsExpertise" title='Save' onclick="hidebtn('ToolsExpertise');" src='save.png'/><img class='img-edit' id="i_ToolsExpertise" title='Edit' onclick="editRecord('ToolsExpertise');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Domain Expertise</td>
		<td class='td-content'><input class='td-input' disabled type=text id='DomainExpertise' name="DomainExpertise" value="112255"></td>
		<td><img class='img-edit' style="display:none;" id="b_DomainExpertise" title='Edit' onclick="hidebtn('DomainExpertise');" src='save.png'/><img class='img-edit' id="i_DomainExpertise" title='Edit' onclick="editRecord('DomainExpertise');" src='edit.png'/> </td>
	  </tr>
	  <tr>
		<td class='td-title'>Work Experience</td>
		<td class='td-content'><input class='td-input' disabled type=text id='WorkExperience' name="WorkExperience" value="112255"></td>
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
      <p class="w3-border w3-padding-large w3-padding-32 w3-center">AD</p>
      <p class="w3-border w3-padding-large w3-padding-64 w3-center">AD</p>
    </div>
  </div>
  <footer id="myFooter">
    <div class="w3-container w3-theme-l2 w3-padding-32">
      <h4>Footer</h4>
    </div>

    <div class="w3-container w3-theme-l1">
      <p>Powered by <a href="" target="_blank">Shahnawaz</a></p>
    </div>
  </footer>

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
