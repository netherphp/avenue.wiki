Classes that support request handling should extend the `Route` base class. Then methods may be annotated using the `RouteHandler` attribute to mark them as willing to answer requests.

```dart
#[Nether\Avenue\Meta\RouteHandler(string $Path, string $Domain, string $Verb)]
```

```dart
use Nether\Avenue\Response;
use Nether\Avenue\Meta\RouteHandler;

class Home
extends Nether\Avenue\Route {

	// answer index requests with the home page.
	#[RouteHandler('/index')]
	public function
	Index():
	void {

		echo 'Home Page';
		return;
	}

	// answer index requests on a specific domain with its own home page.
	#[RouteHandler('/index', 'pegasusgate.net')]
	public function
	Index():
	void {

		echo 'Home Page for PegasusGate';
		return;
	}

	// consume a post request and spit out json.
	#[RouteHandler('/submit', Verb: 'POST')]
	public function
	Submit():
	void {

		$this->Response->SetContentType(Response::ContentTypeJSON);
		
		echo json_encode([
			'Error'   => 0,
			'Message' => 'OK'
		]);

		return;
	}

}
```


# 