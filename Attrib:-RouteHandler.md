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


If methods ask for an `$ExtraData` argument they will be given a `Common\Datastore` that exists for the duration of the request. It must come after any path slot arguments.

```dart
class Home
extends Nether\Avenue\Route {

	// answer index requests with the home page.
	#[RouteHandler('/news/:ArticleID:')]
	public function
	Article(int $ArticleID, Nether\Common\Datastore $ExtraData):
	void {

		echo 'Home Page';
		return;
	}

}
```


If a WillAnswerRequest method adds data to $ExtraData, you can ask for the keys it adds to be expanded by including them as arguments on the final request handler as well.

```dart
class Home
extends Nether\Avenue\Route {

	// answer index requests with the home page.
	#[RouteHandler('/news/:ArticleID:')]
	#[WillConfirmAnswerRequest]
	public function
	Article(int $ArticleID, News\Article $Article):
	void {

		echo 'Home Page';
		return;
	}

	public function
	ArticleWillAnswerRequest(int $ArticleID, Common\Datastore $ExtraData):
	int {

		$Article = News\Article::GetByID($ArticleID);

		if(!$Article)
		return Avenue\Response::CodeNotFound;

		$ExtraData['Article'] = $Article;

		return Avenue\Response::CodeOK;
	}

}
```