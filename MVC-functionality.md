### Use (MVC old functionality)
### Create Controller:

Within the application / folder you can create a file with the name of the controller you want to create, the same controller execute when you enter http: //url.axample/index.php/:controllerName.
The driver must have the basic format:

```php
    //file: application/controller/example.php
	class Example extends Controller{
		function __construct(){
			parent::__construct();
		}
		public function index(){
			$this->load->view("inicio/index");
		}
	}
```

### Upload Views and Templates

Within each controller is possible to load views and models using the method load:

```php
    //load view in folder application/views
	$this->load->view("index");

	//load model in folder application/model
	$this->load->model("login_model");
```

### Data in views:
Views can receive parameters from the controller passing an associative array to the function:

```php
	$data["subscribers"] = 2000;
	$this->load->view("examples/index",$data);
```
This is in the view as a normal variable
```html
	<?php echo $cantidad;?>
```
### Templates for views:
To create templates we must create a file inside the application/view/template folder and within declare an array of views to load. The name view will be replace with the current dinamic view:
```php
		$template=array("index/header","view","index/footer");
```
Each element of the array is a view, to load a template we use the method load:
```php
    //in example controller
    //the first argument is the view and the second is the template
	$this->load->template("example","some_view");
	//or with some data
	$data["subscribers"] = 2000;
	$this->load->template("example", "some_view", $data);
```

### Create a Model:


To create a model is necessary to configure the database file in application/config/database.php
After properly putting the data for the connection we create the model:
```php
	Class Login_model extends Model{
		function __construct(){
			parent::__construct();
		}
		function buscar usuarios($usuarios){
			$usuarios = $this->db->new_query("SELECT * FROM users");
			return $this->db->fetch_all($usuarios);//metod creado para hacer un fetch all usando mysqli
		}
	}
```