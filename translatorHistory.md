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
        <!-- DATA TABLES -->
        <link href="css/datatables/dataTables.bootstrap.css" rel="stylesheet" type="text/css" />
        <!-- Theme style -->
        <link href="css/AdminLTE.css" rel="stylesheet" type="text/css" />

        <!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
        <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
        <!--[if lt IE 9]>
          <script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
          <script src="https://oss.maxcdn.com/libs/respond.js/1.3.0/respond.min.js"></script>
        <![endif]-->
        <script type="text/javascript" src="http://ajax.googleapis.com/
ajax/libs/jquery/1.5/jquery.min.js"></script>

    </head>
    <body class="skin-blue">
        <!-- header logo: style can be found in header.less -->
  <?php include 'include/header.php';
  $menu="history";

  ?>
  <link rel="stylesheet" type="text/css" href="css/jquery.dataTables.css">
  <script type="text/javascript" language="javascript" src="js/jquery.js"></script>

		<script type="text/javascript" language="javascript" src="js/jquery.dataTables.js"></script>
		<script type="text/javascript" language="javascript" >
						
			$(document).ready(function() {
				var dataTable = $('#employee-grid').DataTable( {
					"processing": true,
					"serverSide": true,
					"ajax":{
						url :"ajax/TaHistory.php", // json datasource
						type: "post",  // method  , by default get
						error: function(){  // error handling
							$(".employee-grid-error").html("");
							$("#employee-grid").append('<tbody class="employee-grid-error"><tr><th colspan="3">No data found in the server</th></tr></tbody>');
							$("#employee-grid_processing").css("display","none");
							
						}
					}
				} );
                $("#employee-grid_filter").css("display","none");  // hiding global search box
				$('.search-input-text').on( 'keyup click', function () {   // for text boxes
					var i =$(this).attr('data-column');  // getting column index
					var v =$(this).val();  // getting search input value
					dataTable.columns(i).search(v).draw();
				} );
				$('.search-input-select').on( 'change', function () {   // for select box
					var i =$(this).attr('data-column');  
					var v =$(this).val();  
					dataTable.columns(i).search(v).draw();
				} );
				//dataTable.draw(); // force to draw datatable
				$('#exceldnd').on( 'click', function () {   // for download  
					var idArray = [];
$('.distributedId').each(function () {
    idArray.push(this.id);
});
//alert(idArray[0]);
window.open(
  "report/HistoryReport.php?id="+idArray);
				} );		
			} );
			
		</script>
		
        <div class="wrapper row-offcanvas row-offcanvas-left">
            <!-- Left side column. contains the logo and sidebar -->
<?php include 'include/left.php';?>

            <!-- Right side column. Contains the navbar and content of the page -->
            <aside class="right-side">
                <!-- Content Header (Page header) -->
                <section class="content-header">
                    <h1>
                       Members History
                    </h1>
                    <ol class="breadcrumb">
                        <li><a href="#"><i class="fa fa-dashboard"></i> Home</a></li>
                        <li><a href="#">Tables</a></li>
                        <li class="active">Data tables</li>
                    </ol>
                </section>

                <!-- Main content -->
                <section class="content">
                    <div class="row">
                        <div class="col-xs-12">
                            <div class="box">
							<div class="box">
                                <div class="box-header">
                                    <h3 class="box-title">Advance Search</h3><a id='exceldnd' title='Download' href="javascript:void(0);" ><img src='img/excel.png'></a> <!-- id='exceldnd' add this to work -->
                                </div><!-- /.box-header -->
                                <div class="box-body">
                                    <table class="table table-bordered">
                                        <tbody>
										<tr>
                                            <th>Name</th>
                                            <th><input type="text" data-column="0"  class="search-input-text"></th>
                                            <th>Email</th>
                                            <th><input type="text" data-column="1"  class="search-input-text"></th>
											<th>Mobile</th>
                                            <th><input type="text" data-column="2"  class="search-input-text"></th>
                                        </tr>
										
                                    </tbody></table>
                                </div><!-- /.box-body -->
                            </div>
                                <div class="box-body table-responsive">
								<table id="employee-grid"  class="table table-bordered table-striped">
					            
								<thead>
                                            <tr>				
                                                <th>S no.</th>
                                                <th>Name</th>
                                                <th>Email</th>
                                                <th>Action</th>
												<th>Date</th>
                                                <th>Comment</th>
												<th>Actor</th>
                                        </tr>
                                        </thead>
			</table>
                                   
                                </div><!-- /.box-body -->
								
                            </div><!-- /.box -->
                        </div>
                    </div>

                </section><!-- /.content -->
            </aside><!-- /.right-side -->
        </div><!-- ./wrapper -->


        
        <!-- Bootstrap -->
        <script src="js/bootstrap.min.js" type="text/javascript"></script>
       
        <!-- AdminLTE App -->
        <script src="js/AdminLTE/app.js" type="text/javascript"></script>
       

    </body>
</html>