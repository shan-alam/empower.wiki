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
    var email='';var service='';
	var detail;
	email = $('#m_email').val();
	service = $('#m_service').val();
	if(email=='' || service==''){ 
	 alert('Enter a valid Email Id and Service');
	 return false;
	}
	var dataString = 'email='+ email+'&service='+service;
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
		  $("#service_status").val(detail[2]);
		  $('#start_date').val(detail[3]);
		  $("#end_date").val(detail[4]);
		  $("#extend_days").val(detail[5]);
		  $("#service_id").val(detail[6]);
		  $("#service").val(detail[7]);
	  }else{
		  alert('Invalid Email Id');
		  $('#m_id').val('');
		  $('#m_name').val('');
		  $("#service_status").val(0);
		  $('#start_date').val('');
		  $("#end_date").val('');
		  $("#extend_days").val('');
		  $("#service_id").val('');
		  $("#service").val('');
	  }
    }
});

	
}
</script>
    </head>
    <body class="skin-blue">
        
        <!-- header logo: style can be found in header.less -->
<?php include 'include/header.php';
//error_reporting(0);
if(isset($_POST['m_id'])){
 $id = $_POST['m_id'];
 $service = $_POST['service'];
 $status = $_POST['service_status'];
 $start_date = date('Y-m-d',strtotime(str_replace('/','-',trim($_POST['start_date']))));
 $end_date = date('Y-m-d',strtotime(str_replace('/','-',trim($_POST['end_date']))));
 $extend_days = $_POST['extend_days'];
 $service_id = $_POST['service_id'];
 $actor=$_SESSION['UserA_id'];
 
 if($start_date == '' || $end_date==''){ echo "<script>alert('Enter Start & End Date');window.location='manage_status.php';</script>";die();}
 if($service == '' || $status==''){echo "<script>alert('Something went wrong');window.location='manage_status.php';</script>";die();}
 
 if($status == 1){
	if($service_id == 0){
	    $mem_email = mysql_fetch_assoc(mysql_query("SELECT Email FROM register where id = '$id'"));
		$query = "INSERT INTO ta_user_services(mem_id,email,service_type,start_date,end_date,extend_days,status) VALUES('$id','{$mem_email['Email']}','$service','$start_date','$end_date','$extend_days',1)";
	}else{
		$query = "UPDATE ta_user_services SET start_date='$start_date',end_date='$end_date',extend_days='$extend_days',status=1 WHERE mem_id='$id' AND service_type='$service'";
	}
	if(mysql_query($query)){
	 $res = mysql_query("UPDATE register SET Listing='Paid User' WHERE id=$id");
	 $comment = "Change in service $service";
	 mysql_query("INSERT INTO ta_member_history (member_id,action,actor,comment,date) VALUES($id,3,$actor,'$comment',now())");
	 if($res){
	  echo "<script>alert('Status has been updated successfully');
			window.location='manage_status.php';
			</script>";
	 }
  }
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
										<div class="form-group">
                                            <label for="exampleInputEmail1">Select Service </label>
											<select id="m_service" name="m_service" class="form-control" required>
											<option value='General'>General</option>
											<option value='Banner'>Banner</option>
											<option value='Tender'>Tender</option>
											<option value='Premium'>Premium</option>
											</select>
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
											 <input id='m_id' type="hidden" name="m_id" required>
											 <input id='service_id' type="hidden" name="service_id" required>
											 <input id='service' type="hidden" name="service" required>
                                            </div>
											<br/>
										<div class="form-group">
											<label for="payment">Service Status</label>
                                             <select id="service_status" name="service_status" class="form-control" required>
											<option value='0'>Inactive</option>
											<option value='1'>Active</option>
											</select>
                                        </div>
										<div class="form-group">
                                            <label for="radio">Payment Start Date (YYYY-MM-DD)</label> &nbsp; : &nbsp;
                                            <input type="text" id='start_date' name="start_date" class="form-control"  placeholder="Enter Date" required>
                                        </div>
										<div class="form-group">
                                            <label for="radio">Payment End Date (YYYY-MM-DD)</label> &nbsp; : &nbsp;
                                            <input type="text" id='end_date' name="end_date" class="form-control"  placeholder="Enter Date" required>
                                        </div>
                                        <div class="form-group">
                                            <label for="radio">Extend Package (In days)</label> &nbsp; : &nbsp;
                                            <input type="text" id='extend_days' name="extend_days" class="form-control numeric"  placeholder="Enter Days in number" required>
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
		<script>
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
        <!-- jQuery 2.0.2 -->
        <script src="http://ajax.googleapis.com/ajax/libs/jquery/2.0.2/jquery.min.js"></script>
        <!-- Bootstrap -->
        <script src="js/bootstrap.min.js" type="text/javascript"></script>
        <!-- AdminLTE App -->
        <script src="js/AdminLTE/app.js" type="text/javascript"></script>        
    </body>
</html>
