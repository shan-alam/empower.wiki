<?php
$status=$_POST["status"];
$firstname=$_POST["firstname"];
$amount=$_POST["amount"];
$txnid=$_POST["txnid"];
$posted_hash=$_POST["hash"];
$key=$_POST["key"];
$productinfo=$_POST["productinfo"];
$email=$_POST["email"];
$salt="oWA210CT";
//print_r($_POST);die;
If (isset($_POST["additionalCharges"])) {
       $additionalCharges=$_POST["additionalCharges"];
        $retHashSeq = $additionalCharges.'|'.$salt.'|'.$status.'|||||||||||'.$email.'|'.$firstname.'|'.$productinfo.'|'.$amount.'|'.$txnid.'|'.$key;
        
                  }
	else {	  

        $retHashSeq = $salt.'|'.$status.'|||||||||||'.$email.'|'.$firstname.'|'.$productinfo.'|'.$amount.'|'.$txnid.'|'.$key;

         }
		 $hash = hash("sha512", $retHashSeq);
		 
       if ($hash != $posted_hash) {
	     // echo "Invalid Transaction. Please <a href='http://translatorsassociation.in'>try again</a>";die;
		  //echo "Please do not refresh or press back button";
		   }
	   else if($status != 'success'){
           echo "Transaction failed. Please <a href='http://translatorsassociation.in'>try again</a>";die;
	   }else{
		   echo "wait redirecting........";
	   }
?>
<html>
<head>
<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.5/jquery.min.js"></script>
<head>
<body>
<form action='final.php' id='payuForm' method='post' name='payuForm'>
<?php
foreach ($_POST as $a => $b) {
echo "<input type='hidden' name='".htmlentities($a)."' value='".htmlentities($b)."'>";
}
?>
<input style="display:none;" type="submit" id="frm">
</form>

<script>
$(document).ready(function(){
     $("#payuForm").submit();
});
//$("#frm").trigger("click");
</script>
</body>
</html>