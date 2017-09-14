<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <title>TranslatorsAssociation.in</title>
        <meta content='width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no' name='viewport'>
        <!-- bootstrap 3.0.2 -->
        <link href="css/bootstrap.min.css" rel="stylesheet" type="text/css" />
        <!-- font Awesome -->
        <link href="css/font-awesome.min.css" rel="stylesheet" type="text/css" />
        <!-- Ionicons -->
        <link href="css/ionicons.min.css" rel="stylesheet" type="text/css" />
        <!-- Theme style -->
        <link href="css/AdminLTE.css" rel="stylesheet" type="text/css" />
		<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.5/jquery.min.js"></script>

		 <script type="text/javascript">
function populateData(){
    var email='';
	var detail;
	email = $('#m_email').val();
	if(email==''){ 
	 alert('Enter a valid Email Id');
	 return false;
	}
	var dataString = 'email='+ email;
	$.ajax({
    type: "POST",
    url: "ajax/populateServiceStatus.php",
    data: dataString,
    cache: false,
    success: function(html)
    { 
	  if(html != '####'){
		  detail = html.split("#");
		  $('#m_id').val(detail[0]);
		  $('#m_name').val(detail[1]);
		  $('#m_date').val(detail[3]);
		  $("#m_user").val(detail[2]);
		  $("#m_service").val(detail[4]);
	  }else{
		alert('Invalid Email Id');
		$('#m_id').val('');
		$('#m_name').val('');
		$('#m_date').val('');
		$("#m_user").val('');
	    $("#m_service").val('');
	  }
    }
});

	
}
</script>
    </head>
    <body class="skin-blue">
        
        <!-- header logo: style can be found in header.less -->
<?php include 'include/header.php';
error_reporting(0);
if(isset($_POST['m_id'])){
 $id = $_POST['m_id'];
 $type = $_POST['m_user'];
 $payment = $_POST['m_service'];
 $actor=$_SESSION['UserA_id'];
 $date = date('Y-m-d',strtotime(str_replace('/','-',trim($_POST['m_date']))));
 if($date == ''){
  echo "<script>alert('Enter Date');
        window.location='manage_status.php';
        </script>";die;
 }
 $query = "UPDATE register SET Listing='$type',PackageEnd='$date',PaymentStatus='$payment' WHERE id=$id";
 $res = mysql_query($query);
 $comment = 'Change in service status';
 mysql_query("INSERT INTO ta_member_history (member_id,action,actor,comment,date) VALUES($id,3,$actor,'$comment',now())");
 if($res){
  echo "<script>alert('Status has been updated successfully');
        window.location='manage_status.php';
        </script>";
 }
}
$menu="adduser";
?>
        <div class="wrapper row-offcanvas row-offcanvas-left">
            <!-- Left side column. contains the logo and sidebar -->
			<?php 
        if(isset($_POST['submit'])){
            @extract($_POST);

        }
        
        ?>
            <?php include 'include/left.php';?>

            <!-- Right side column. Contains the navbar and content of the page -->
            <aside class="right-side">
                <!-- Content Header (Page header) -->
                <section class="content-header">
                    <h1>
                        Member Status
                    </h1>
                    <ol class="breadcrumb">
                        <li><a href="index.php"><i class="fa fa-dashboard"></i> Home</a></li>
                        <li class="active">Member Status</li>
                    </ol>
                </section>

                <!-- Main content -->
                <section class="content">
                    <div class="row">
                        <!-- left column -->
                        <div class="col-md-6">
                            <!-- general form elements -->
                            <div class="box box-primary">
                                <div class="box-header">
                                    <h3 class="box-title">Manage Status</h3>
                                </div><!-- /.box-header -->
                                <!-- form start -->
                                    <div class="box-body">
                                        <div class="form-group">
                                            <label for="radio">Enter email to get details</label> &nbsp; : &nbsp;
                                             <input type="text" id='m_email' name="m_email" class="form-control"  placeholder="Enter Email" required>
                                            </div>
                                    </div><!-- /.box-body -->

                                    <div class="box-footer">
                                        <button type="submit" onclick='populateData()' name="submit" class="btn btn-info">Get Detail</button>
                                    </div>
								</div>
								<div class="box box-primary">
								<form role="form" action="manage_status.php" method="post" enctype="multipart/form-data">
                                    <div class="box-body">
                                        <div class="form-group">
                                            <label for="radio">Member Name</label> &nbsp; : &nbsp;
                                             <input disabled id='m_name' type="text" name="m_name" class="form-control" required>
											 <input id='m_id' type="hidden" name="m_id" class="form-control" required>
                                            </div>
											<br/>
										<div class="form-group">
                                            <label for="exampleInputEmail1">User Type</label>
											<select id="m_user" name="m_user" class="form-control" required>
											<option value='Free Listing'>Free Listing</option>
											<option value='Paid User'>Paid User</option>
											</select>
										</div>
										<div class="form-group">
											<label for="payment">Payment Status</label>
                                             <select id="m_service" name="m_service" class="form-control" required>
											<option value='0'>Inactive</option>
											<option value='1'>Active</option>
											</select>
                                        </div>
											<div class="form-group">
                                            <label for="radio">Payment End Date (YYYY-MM-DD)</label> &nbsp; : &nbsp;
                                             <input type="text" id='m_date' name="m_date" class="form-control"  placeholder="Enter Date" required>
                                            </div>
                                            
                                    </div><!-- /.box-body -->

                                    <div class="box-footer">
                                        <button type="submit" name="submit" class="btn btn-primary">Update Record</button>
                                    </div>
                                </form>
                            </div><!-- /.box -->

                            
                        </div><!--/.col (left) -->
    
                    </div>   <!-- /.row -->
                </section><!-- /.content -->
            </aside><!-- /.right-side -->
        </div><!-- ./wrapper -->
        <!-- jQuery 2.0.2 -->
        <script src="http://ajax.googleapis.com/ajax/libs/jquery/2.0.2/jquery.min.js"></script>
        <!-- Bootstrap -->
        <script src="js/bootstrap.min.js" type="text/javascript"></script>
        <!-- AdminLTE App -->
        <script src="js/AdminLTE/app.js" type="text/javascript"></script>        
    </body>
</html>
