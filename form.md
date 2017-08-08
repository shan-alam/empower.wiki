<?php
include '../lib/DBConfig.php';
session_start();
$con=new DBConfig();
$result = $con->findByQuery("SELECT * FROM register WHERE Email = '{$_SESSION['UserId']}'");
$res = mysql_fetch_assoc($result);

// Merchant key here as provided by Payu
$MERCHANT_KEY = "yI2Qv7";

// Merchant Salt as provided by Payu
$SALT = "oWA210CT";

// End point - change to https://secure.payu.in for LIVE mode
//$PAYU_BASE_URL = "https://test.payu.in";
$PAYU_BASE_URL = "https://secure.payu.in";

$action = '';

$posted = array();
if(!empty($_POST) && isset($_POST['key'])) {
    //print_r($_POST);
  foreach($_POST as $key => $value) {    
    $posted[$key] = $value; 
  }
}else{
	$escapedGet = array_map('mysql_real_escape_string', $_POST);
extract($escapedGet);
	//@extract($_POST);
}

$formError = 0;

if(empty($posted['txnid'])) {
  // Generate random transaction id
  $txnid = substr(hash('sha256', mt_rand() . microtime()), 0, 20);
} else {
  $txnid = $posted['txnid'];
}
$hash = '';
// Hash Sequence
$hashSequence = "key|txnid|amount|productinfo|firstname|email|udf1|udf2|udf3|udf4|udf5|udf6|udf7|udf8|udf9|udf10";
//$hashSequence = "key|txnid|amount|productinfo|firstname|email|udf1|udf2";
if(empty($posted['hash']) && sizeof($posted) > 0) {
  if(
          empty($posted['key'])
          || empty($posted['txnid'])
          || empty($posted['amount'])
          || empty($posted['firstname'])
          || empty($posted['email'])
          || empty($posted['phone'])
          || empty($posted['productinfo'])
          || empty($posted['surl'])
          || empty($posted['furl'])
		  || empty($posted['service_provider'])
  ) {
    $formError = 1;
  } else {
    //$posted['productinfo'] = json_encode(json_decode('[{"name":"tutionfee","description":"","value":"500","isRequired":"false"},{"name":"developmentfee","description":"monthly tution fee","value":"1500","isRequired":"false"}]'));
	$hashVarsSeq = explode('|', $hashSequence);
    $hash_string = '';	
	foreach($hashVarsSeq as $hash_var) {
      $hash_string .= isset($posted[$hash_var]) ? $posted[$hash_var] : '';
      $hash_string .= '|';
    }

    $hash_string .= $SALT;


    $hash = strtolower(hash('sha512', $hash_string));
    $action = $PAYU_BASE_URL . '/_payment';
  }
} elseif(!empty($posted['hash'])) {
  $hash = $posted['hash'];
  $action = $PAYU_BASE_URL . '/_payment';
}
?>
<html>
  <head>
  <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.5/jquery.min.js"></script>
  <script>
    var hash = '<?php echo $hash ?>';
    function submitPayuForm() {
      if(hash == '') {
        return;
      }
      var payuForm = document.forms.payuForm;
      payuForm.submit();
    }
  </script>

    <!--<link rel="stylesheet" type="text/css" media="all" href="style.css">
  <link rel="stylesheet" type="text/css" media="all" href="responsive.css">-->
  </head>
  <body onload="submitPayuForm()" style="display:none;">
   <section id="container"style="margin-top:70px;">
		 <?php if($formError) { ?>
      <span style="color:red">Please fill all mandatory fields.</span>
      <br/>
      <br/>
    <?php } ?>
		<h2>TranslatorsAssociation.in</h2>
		<form id="hongkiat-form" action="<?php echo $action; ?>" method="post" name="payuForm" style="margin-left: 142px;">
		<div id="wrapping" class="clearfix">
			<section id="aligned">
			<!--<input type="text" disabled id="name" value="<?php echo (empty($posted['firstname'])) ? $res['Name'] : $posted['firstname']; ?>" tabindex="1" class="txtinput">
			<input type="email" disabled id="email" value="<?php echo (empty($posted['email'])) ? $res['Email'] : $posted['email']; ?>" tabindex="2" class="txtinput">
		   <input type="tel" disabled id="telephone" value="<?php echo (empty($posted['phone'])) ? $res['Mobile'] : $posted['phone']; ?>" tabindex="4" class="txtinput">
		    <input type="tel" disabled id="amo" value="<?php echo (empty($posted['amount'])) ? number_format($total) : number_format($posted['amount']); ?>" tabindex="4" class="txtinput">
		     -->
			 <input type="hidden" name="key" value="<?php echo $MERCHANT_KEY ?>" />
      <input type="hidden" name="hash" value="<?php echo $hash; ?>"/>
      <input type="hidden" name="txnid" value="<?php echo $txnid ?>" />
      
        <input type="hidden" name="amount" value="<?php echo (empty($posted['amount'])) ? $total : $posted['amount'] ?>" />
        <input type="hidden" name="firstname" id="firstname" value="<?php echo (empty($posted['firstname'])) ? $res['Name'] : $posted['firstname']; ?>" />
        <input type="hidden" name="email" id="email" value="<?php echo (empty($posted['email'])) ? $res['Email'] : $posted['email']; ?>" />
        <input type="hidden" name="phone" value="<?php echo (empty($posted['phone'])) ? $res['Mobile'] : $posted['phone']; ?>" />
        <textarea style="display:none;" name="productinfo"><?php echo (empty($posted['productinfo'])) ? 'Trannlator' : $posted['productinfo'] ?></textarea>
        <input name="surl" type="hidden" value="<?php echo (empty($posted['surl'])) ? 'http://translatorsassociation.in/payment/success.php' : $posted['surl'] ?>" size="64" />
        <input name="furl" type="hidden" value="<?php echo (empty($posted['furl'])) ? 'http://translatorsassociation.in/payment/failure.php' : $posted['furl'] ?>" size="64" />
        <input type="hidden" name="service_provider" value="payu_paisa" size="64" />
		
		<?php if(isset($_POST['combo'])){
			$query = "INSERT INTO `ta_temp_transaction`(`txn_id`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`mem_id`,`status`)
					  VALUES('$txnid','General','','$dur','','','','',now(),'{$res['id']}',0);";
			mysql_query($query);
		 }
		if(isset($_POST['banner'])){
			$query = "INSERT INTO `ta_temp_transaction`(`txn_id`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`mem_id`,`status`)
					  VALUES('$txnid','Banner','','Yearly','','','','',now(),'{$res['id']}',0);";
			mysql_query($query);
		}
		if(isset($_POST['tender'])){
			$query = "INSERT INTO `ta_temp_transaction`(`txn_id`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`mem_id`,`status`)
					  VALUES('$txnid','Tender','','Yearly','','','','',now(),'{$res['id']}',0);";
			mysql_query($query);
		}
		if(isset($_POST['premium'])){
			$query = "INSERT INTO `ta_temp_transaction`(`txn_id`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`mem_id`,`status`)
					  VALUES('$txnid','Premium','$premium','Yearly','$country','$state','$service','$language',now(),'{$res['id']}',0);";
			mysql_query($query);
		 }
		?>
        <input type="hidden" name="udf1" value="<?php echo $_SESSION['id'];?>">
          <?php if(!$hash) { ?>
		  <section id="buttons">
			<input type="submit" name="submit" id="submitbtn" class="submitbtn" tabindex="7" value="Submit this!">
			<br style="clear:both;">
		</section>
          <?php } ?>
			</section>
		</div>
		</form>
		  <script>
$(document).ready(function(){
     $("#submitbtn").click();
});

</script>
	</section>
  </body>
</html>
