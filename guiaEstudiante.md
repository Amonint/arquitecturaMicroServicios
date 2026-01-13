# Guía del Estudiante - Arquitectura de Microservicios

Esta guía te ayudará a entender y extender el proyecto de arquitectura de microservicios con Laravel Lumen.

## 📚 Tabla de Contenidos

1. [Introducción](#introducción)
2. [Estructura del Proyecto](#estructura-del-proyecto)
3. [Crear un Nuevo Microservicio](#crear-un-nuevo-microservicio)
4. [Integrar el Nuevo Servicio con el Gateway](#integrar-el-nuevo-servicio-con-el-gateway)
5. [Consumir Otros Servicios desde el Nuevo Microservicio](#consumir-otros-servicios-desde-el-nuevo-microservicio)
6. [Ejemplo Completo: Servicio de Reviews](#ejemplo-completo-servicio-de-reviews)
7. [Ejemplo Completo: Servicio de Ratings](#ejemplo-completo-servicio-de-ratings)
8. [Pruebas y Validación](#pruebas-y-validación)
9. [Mejores Prácticas](#mejores-prácticas)

---

## Introducción

Este proyecto implementa una arquitectura de microservicios donde cada servicio es independiente y se comunica mediante HTTP REST. El Gateway actúa como punto de entrada único para todos los clientes.

### Objetivos de Aprendizaje

Al finalizar esta guía, serás capaz de:

- ✅ Crear un nuevo microservicio desde cero
- ✅ Integrar un nuevo servicio con el API Gateway
- ✅ Consumir otros microservicios desde tu nuevo servicio
- ✅ Implementar validaciones entre servicios
- ✅ Probar y validar tu implementación

---

## Estructura del Proyecto

```
arquitecturaMicroServicios/
├── LumenAuthorsApi/          # Microservicio de Autores
├── LumenBooksApi/            # Microservicio de Libros
├── LumenGatewayApi/          # API Gateway
├── LumenRatingsApi/          # Microservicio de Ratings
└── [TuNuevoServicio]/        # Tu nuevo microservicio
```

### Componentes Clave de un Microservicio

Cada microservicio debe tener:

1. **Modelo** (`app/Model.php`): Representa la entidad de base de datos
2. **Controlador** (`app/Http/Controllers/Controller.php`): Maneja las peticiones HTTP
3. **Rutas** (`routes/web.php`): Define los endpoints del servicio
4. **Migraciones** (`database/migrations/`): Define la estructura de la base de datos
5. **Trait ApiResponser** (`app/Traits/ApiResponser.php`): Estandariza las respuestas JSON

---

## Crear un Nuevo Microservicio

En esta sección aprenderás a crear un nuevo microservicio paso a paso. Usaremos el ejemplo de un **Servicio de Reviews** que permitirá a los usuarios dejar reseñas de libros.

### Paso 1: Crear la Estructura del Proyecto

#### 1.1 Crear el directorio del nuevo servicio

```bash
cd arquitecturaMicroServicios
mkdir LumenReviewsApi
cd LumenReviewsApi
```

#### 1.2 Instalar Lumen usando Composer

```bash
composer create-project laravel/lumen .
```

O si prefieres crear el proyecto manualmente, copia la estructura de `LumenAuthorsApi` o `LumenBooksApi` como base.

#### 1.3 Configurar composer.json

Asegúrate de que `composer.json` tenga las dependencias correctas:

```json
{
    "require": {
        "php": ">=8.1",
        "laravel/lumen-framework": "^10.0",
        "vlucas/phpdotenv": "^5.5",
        "guzzlehttp/guzzle": "^7.8"
    },
    "require-dev": {
        "fakerphp/faker": "^1.9.1",
        "phpunit/phpunit": "^10.0",
        "mockery/mockery": "^1.6"
    }
}
```

> **Nota**: Agregamos `guzzlehttp/guzzle` porque nuestro servicio consumirá otros microservicios.

### Paso 2: Configurar Variables de Entorno

Crea el archivo `.env` en `LumenReviewsApi/.env`:

```env
APP_NAME=LumenReviewsApi
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8003
APP_TIMEZONE=UTC

DB_CONNECTION=sqlite
DB_DATABASE=/ruta/completa/a/LumenReviewsApi/database/database.sqlite

# URLs de otros servicios que consumiremos
AUTHORS_SERVICE_BASE_URL=http://localhost:8001
BOOKS_SERVICE_BASE_URL=http://localhost:8002

LOG_CHANNEL=stack
LOG_SLACK_WEBHOOK_URL=
```

> **Importante**: 
> - El puerto `8003` es para el nuevo servicio
> - Las URLs de `AUTHORS_SERVICE_BASE_URL` y `BOOKS_SERVICE_BASE_URL` son necesarias para consumir esos servicios

### Paso 3: Crear la Migración

Crea el archivo `database/migrations/2024_01_01_000000_create_reviews_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateReviewsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('reviews', function (Blueprint $table) {
            $table->increments('id');
            $table->string('comment');
            $table->integer('rating'); // 1-5 estrellas
            $table->integer('book_id'); // ID del libro (referencia externa)
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('reviews');
    }
}
```

Ejecuta la migración:

```bash
php artisan migrate
```

### Paso 4: Crear el Modelo

Crea el archivo `app/Review.php`:

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Review extends Model
{
    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'comment',
        'rating',
        'book_id',
    ];
}
```

### Paso 5: Crear el Trait ApiResponser

Crea el archivo `app/Traits/ApiResponser.php`:

```php
<?php

namespace App\Traits;

use Illuminate\Http\Response;

trait ApiResponser
{
    public function successResponse($data, $code = Response::HTTP_OK)
    {
        return response()->json(['data' => $data], $code);
    }

    public function errorResponse($message, $code)
    {
        return response()->json(['error' => $message, 'code' => $code], $code);
    }
}
```

### Paso 6: Crear el Trait ConsumesExternalService

Crea el archivo `app/Traits/ConsumesExternalService.php`:

```php
<?php

namespace App\Traits;

use GuzzleHttp\Client;
use GuzzleHttp\Exception\ClientException;

trait ConsumesExternalService
{
    public function performRequest($method, $requestUrl, $formParams = [], $headers = [])
    {
        // Validate baseUri is set
        if (empty($this->baseUri)) {
            throw new \RuntimeException('Base URI is not configured. Please check your .env file.');
        }

        $client = new Client([
            'base_uri' => $this->baseUri,
            'timeout' => 10.0,
        ]);

        if (isset($this->secret)) {
            $headers['Authorization'] = $this->secret;
        }

        $options = ['headers' => $headers];

        if (!empty($formParams)) {
            if (in_array(strtoupper($method), ['GET', 'DELETE'])) {
                $options['query'] = $formParams;
            } else {
                $options['json'] = $formParams;
            }
        }

        try {
            $response = $client->request($method, $requestUrl, $options);

            $body = $response->getBody()->getContents();
            $decoded = json_decode($body, true);

            if (json_last_error() === JSON_ERROR_NONE) {
                // Si la respuesta tiene 'data', extraerlo
                if (isset($decoded['data']) && is_array($decoded) && count($decoded) === 1) {
                    return $decoded['data'];
                }
                return $decoded;
            }
            return $body;
        } catch (ClientException $e) {
            throw $e;
        } catch (\Exception $e) {
            throw $e;
        }
    }
}
```

### Paso 7: Crear los Servicios para Consumir Otros Microservicios

#### 7.1 Servicio para consumir Books

Crea el archivo `app/Services/BookService.php`:

```php
<?php

namespace App\Services;

use App\Traits\ConsumesExternalService;

class BookService
{
    use ConsumesExternalService;

    /**
     * The base uri to be used to consume the books service
     * @var string
     */
    public $baseUri;

    /**
     * The secret to be used to consume the books service
     * @var string
     */
    public $secret;

    public function __construct()
    {
        $this->baseUri = env('BOOKS_SERVICE_BASE_URL');
        $this->secret = env('BOOKS_SERVICE_SECRET');
        
        // Validate configuration
        if (empty($this->baseUri)) {
            throw new \RuntimeException('BOOKS_SERVICE_BASE_URL is not configured in .env file');
        }
    }

    /**
     * Get a single book from the books service
     * @return array
     */
    public function obtainBook($book)
    {
        return $this->performRequest('GET', "/books/{$book}");
    }
}
```

#### 7.2 Servicio para consumir Authors (opcional, si necesitas validar autores)

Crea el archivo `app/Services/AuthorService.php`:

```php
<?php

namespace App\Services;

use App\Traits\ConsumesExternalService;

class AuthorService
{
    use ConsumesExternalService;

    public $baseUri;
    public $secret;

    public function __construct()
    {
        $this->baseUri = env('AUTHORS_SERVICE_BASE_URL');
        $this->secret = env('AUTHORS_SERVICE_SECRET');
        
        if (empty($this->baseUri)) {
            throw new \RuntimeException('AUTHORS_SERVICE_BASE_URL is not configured in .env file');
        }
    }

    /**
     * Get a single author from the authors service
     * @return array
     */
    public function obtainAuthor($author)
    {
        return $this->performRequest('GET', "/authors/{$author}");
    }
}
```

### Paso 8: Crear el Controlador

Crea el archivo `app/Http/Controllers/ReviewController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Traits\ApiResponser;
use App\Review;
use App\Services\BookService;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class ReviewController extends Controller
{
    use ApiResponser;

    /**
     * The service to consume the book service
     * @var BookService
     */
    public $bookService;

    /**
     * Create a new controller instance.
     *
     * @return void
     */
    public function __construct(BookService $bookService)
    {
        $this->bookService = $bookService;
    }

    /**
     * Return the list of reviews
     * @return Illuminate\Http\Response
     */
    public function index()
    {
        $reviews = Review::all();
        return $this->successResponse($reviews);
    }

    /**
     * Create one new review
     * @return Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        // Validar que el libro existe antes de crear la reseña
        try {
            $this->bookService->obtainBook($request->book_id);
        } catch (\Exception $e) {
            return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
        }

        // Validar datos de entrada
        $rules = [
            'comment' => 'required|max:500',
            'rating' => 'required|integer|min:1|max:5',
            'book_id' => 'required|integer|min:1',
        ];

        $this->validate($request, $rules);

        $review = Review::create($request->all());

        return $this->successResponse($review, Response::HTTP_CREATED);
    }

    /**
     * Obtains and show one review
     * @return Illuminate\Http\Response
     */
    public function show($review)
    {
        $review = Review::findOrFail($review);
        return $this->successResponse($review);
    }

    /**
     * Update an existing review
     * @return Illuminate\Http\Response
     */
    public function update(Request $request, $review)
    {
        $review = Review::findOrFail($review);

        // Si se actualiza el book_id, validar que el libro existe
        if ($request->has('book_id')) {
            try {
                $this->bookService->obtainBook($request->book_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        $rules = [
            'comment' => 'max:500',
            'rating' => 'integer|min:1|max:5',
            'book_id' => 'integer|min:1',
        ];

        $this->validate($request, $rules);

        $review->fill($request->all());

        if ($review->isClean()) {
            return $this->errorResponse('At least one value must change', Response::HTTP_UNPROCESSABLE_ENTITY);
        }

        $review->save();

        return $this->successResponse($review);
    }

    /**
     * Remove an existing review
     * @return Illuminate\Http\Response
     */
    public function destroy($review)
    {
        $review = Review::findOrFail($review);
        $review->delete();

        return $this->successResponse($review);
    }
}
```

### Paso 9: Configurar las Rutas

Edita el archivo `routes/web.php`:

```php
<?php

$router->get('/reviews', 'ReviewController@index');
$router->post('/reviews', 'ReviewController@store');
$router->get('/reviews/{review}', 'ReviewController@show');
$router->put('/reviews/{review}', 'ReviewController@update');
$router->patch('/reviews/{review}', 'ReviewController@update');
$router->delete('/reviews/{review}', 'ReviewController@destroy');
```

### Paso 10: Configurar el Exception Handler

Asegúrate de que `app/Exceptions/Handler.php` maneje correctamente las excepciones:

```php
<?php

namespace App\Exceptions;

use Throwable;
use App\Traits\ApiResponser;
use Illuminate\Http\Response;
use GuzzleHttp\Exception\ClientException;
use Illuminate\Validation\ValidationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Laravel\Lumen\Exceptions\Handler as ExceptionHandler;
use Symfony\Component\HttpKernel\Exception\HttpException;

class Handler extends ExceptionHandler
{
    use ApiResponser;

    public function report(Throwable $e)
    {
        parent::report($e);
    }

    public function render($request, Throwable $e)
    {
        if ($e instanceof HttpException) {
            $code = $e->getStatusCode();
            $message = Response::$statusTexts[$code] ?? 'Unknown error';
            return $this->errorResponse($message, $code);
        }

        if ($e instanceof ModelNotFoundException) {
            $model = strtolower(class_basename($e->getModel()));
            return $this->errorResponse("Does not exist any instance of {$model} with the given id", Response::HTTP_NOT_FOUND);
        }

        if ($e instanceof ValidationException) {
            $errors = $e->validator->errors()->getMessages();
            return $this->errorResponse($errors, Response::HTTP_UNPROCESSABLE_ENTITY);
        }

        if ($e instanceof ClientException) {
            $message = $e->getResponse()->getBody()->getContents();
            $code = $e->getResponse()->getStatusCode();
            return $this->errorResponse($message, $code);
        }

        if (env('APP_DEBUG', false)) {
            return parent::render($request, $e);
        }

        return $this->errorResponse('Unexpected error. Try later', Response::HTTP_INTERNAL_SERVER_ERROR);
    }
}
```

### Paso 11: Iniciar el Servicio

```bash
cd LumenReviewsApi
php -S localhost:8003 -t public
```

---

## Integrar el Nuevo Servicio con el Gateway

Ahora que tienes tu nuevo microservicio funcionando, necesitas integrarlo con el Gateway para que los clientes puedan acceder a él a través del punto de entrada único.

### Paso 1: Configurar el Gateway

#### 1.1 Agregar configuración en `LumenGatewayApi/config/services.php`:

```php
<?php

return [
    'authors' => [
        'base_uri' => env('AUTHORS_SERVICE_BASE_URL'),
        'secret' => env('AUTHORS_SERVICE_SECRET'),
    ],

    'books' => [
        'base_uri' => env('BOOKS_SERVICE_BASE_URL'),
        'secret' => env('BOOKS_SERVICE_SECRET'),
    ],

    'reviews' => [
        'base_uri' => env('REVIEWS_SERVICE_BASE_URL'),
        'secret' => env('REVIEWS_SERVICE_SECRET'),
    ],
];
```

#### 1.2 Agregar variables de entorno en `LumenGatewayApi/.env`:

```env
# Reviews Service Configuration
REVIEWS_SERVICE_BASE_URL=http://localhost:8003
REVIEWS_SERVICE_SECRET=
```

### Paso 2: Crear el Servicio en el Gateway

Crea el archivo `LumenGatewayApi/app/Services/ReviewService.php`:

```php
<?php

namespace App\Services;

use App\Traits\ConsumesExternalService;

class ReviewService
{
    use ConsumesExternalService;

    /**
     * The base uri to be used to consume the reviews service
     * @var string
     */
    public $baseUri;

    /**
     * The secret to be used to consume the reviews service
     * @var string
     */
    public $secret;

    public function __construct()
    {
        $this->baseUri = config('services.reviews.base_uri');
        $this->secret = config('services.reviews.secret');
        
        // Validate configuration
        if (empty($this->baseUri)) {
            throw new \RuntimeException('REVIEWS_SERVICE_BASE_URL is not configured in .env file');
        }
    }

    /**
     * Get the full list of reviews from the reviews service
     * @return string
     */
    public function obtainReviews()
    {
        return $this->performRequest('GET', '/reviews');
    }

    /**
     * Create an instance of review using the reviews service
     * @return string
     */
    public function createReview($data)
    {
        return $this->performRequest('POST', '/reviews', $data);
    }

    /**
     * Get a single review from the reviews service
     * @return string
     */
    public function obtainReview($review)
    {
        return $this->performRequest('GET', "/reviews/{$review}");
    }

    /**
     * Edit a single review from the reviews service
     * @return string
     */
    public function editReview($data, $review)
    {
        return $this->performRequest('PUT', "/reviews/{$review}", $data);
    }

    /**
     * Remove a single review from the reviews service
     * @return string
     */
    public function deleteReview($review)
    {
        return $this->performRequest('DELETE', "/reviews/{$review}");
    }
}
```

### Paso 3: Crear el Controlador en el Gateway

Crea el archivo `LumenGatewayApi/app/Http/Controllers/ReviewController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Traits\ApiResponser;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use App\Services\ReviewService;
use App\Services\BookService;

class ReviewController extends Controller
{
    use ApiResponser;

    /**
     * The service to consume the review service
     * @var ReviewService
     */
    public $reviewService;

    /**
     * The service to consume the book service
     * @var BookService
     */
    public $bookService;

    /**
     * Create a new controller instance.
     *
     * @return void
     */
    public function __construct(ReviewService $reviewService, BookService $bookService)
    {
        $this->reviewService = $reviewService;
        $this->bookService = $bookService;
    }

    /**
     * Retrieve and show all the reviews
     * @return Illuminate\Http\Response
     */
    public function index()
    {
        return $this->successResponse($this->reviewService->obtainReviews());
    }

    /**
     * Creates an instance of review
     * @return Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        // Validar que el libro existe antes de crear la reseña
        if ($request->has('book_id')) {
            try {
                $this->bookService->obtainBook($request->book_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        return $this->successResponse(
            $this->reviewService->createReview($request->all()),
            Response::HTTP_CREATED
        );
    }

    /**
     * Obtain and show an instance of review
     * @return Illuminate\Http\Response
     */
    public function show($review)
    {
        return $this->successResponse($this->reviewService->obtainReview($review));
    }

    /**
     * Updated an instance of review
     * @return Illuminate\Http\Response
     */
    public function update(Request $request, $review)
    {
        // Validar que el libro existe si se está actualizando
        if ($request->has('book_id')) {
            try {
                $this->bookService->obtainBook($request->book_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        return $this->successResponse(
            $this->reviewService->editReview($request->all(), $review)
        );
    }

    /**
     * Removes an instance of review
     * @return Illuminate\Http\Response
     */
    public function destroy($review)
    {
        return $this->successResponse($this->reviewService->deleteReview($review));
    }
}
```

### Paso 4: Agregar Rutas en el Gateway

Edita `LumenGatewayApi/routes/web.php` y agrega las rutas de reviews:

```php
<?php

// ... rutas existentes de authors y books ...

/**
 * Reviews routes
 */
$router->get('/reviews', 'ReviewController@index');
$router->post('/reviews', 'ReviewController@store');
$router->get('/reviews/{review}', 'ReviewController@show');
$router->put('/reviews/{review}', 'ReviewController@update');
$router->patch('/reviews/{review}', 'ReviewController@update');
$router->delete('/reviews/{review}', 'ReviewController@destroy');
```

### Paso 5: Reiniciar el Gateway

Reinicia el Gateway para que cargue las nuevas configuraciones:

```bash
# Detener el Gateway (Ctrl+C)
# Luego reiniciarlo
cd LumenGatewayApi
php -S localhost:8000 -t public
```

---

## Consumir Otros Servicios desde el Nuevo Microservicio

En el ejemplo anterior, el servicio de Reviews consume el servicio de Books para validar que un libro existe antes de crear una reseña. Aquí te explicamos cómo hacerlo:

### Conceptos Clave

1. **Trait ConsumesExternalService**: Proporciona el método `performRequest()` para hacer peticiones HTTP
2. **Servicios**: Clases que encapsulan la lógica para consumir otros microservicios
3. **Validación**: Siempre valida que los recursos externos existan antes de crear relaciones

### Ejemplo: Validar que un Libro Existe

En el `ReviewController`, antes de crear una reseña:

```php
public function store(Request $request)
{
    // Validar que el libro existe
    try {
        $this->bookService->obtainBook($request->book_id);
    } catch (\Exception $e) {
        return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
    }

    // Si el libro existe, crear la reseña
    $review = Review::create($request->all());
    return $this->successResponse($review, Response::HTTP_CREATED);
}
```

### Ejemplo: Obtener Información Combinada

Si necesitas combinar información de múltiples servicios, puedes hacerlo así:

```php
public function showWithBookInfo($review)
{
    $review = Review::findOrFail($review);
    
    // Obtener información del libro
    try {
        $book = $this->bookService->obtainBook($review->book_id);
        $review->book = $book;
    } catch (\Exception $e) {
        // Manejar error si el libro no existe
    }
    
    return $this->successResponse($review);
}
```

---

## Ejemplo Completo: Servicio de Reviews

### Estructura Final del Proyecto

```
LumenReviewsApi/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── ReviewController.php
│   ├── Services/
│   │   ├── BookService.php
│   │   └── AuthorService.php
│   ├── Traits/
│   │   ├── ApiResponser.php
│   │   └── ConsumesExternalService.php
│   ├── Review.php
│   └── Exceptions/
│       └── Handler.php
├── database/
│   ├── migrations/
│   │   └── 2024_01_01_000000_create_reviews_table.php
│   └── database.sqlite
├── routes/
│   └── web.php
└── .env
```

### Endpoints Disponibles

Una vez integrado con el Gateway, los endpoints serán:

- `GET http://localhost:8000/reviews` - Listar todas las reseñas
- `POST http://localhost:8000/reviews` - Crear una reseña
- `GET http://localhost:8000/reviews/{id}` - Obtener una reseña específica
- `PUT http://localhost:8000/reviews/{id}` - Actualizar una reseña
- `DELETE http://localhost:8000/reviews/{id}` - Eliminar una reseña

---

## Ejemplo Completo: Servicio de Ratings

### Descripción del Servicio

El servicio de Ratings permite a los usuarios calificar libros con un sistema de 1-5 estrellas. A diferencia del servicio de Reviews que permite comentarios extensos, este servicio se enfoca únicamente en calificaciones numéricas.

**Características principales:**
- Sistema de calificación de 1-5 estrellas
- Un usuario solo puede calificar cada libro una vez (restricción única)
- Validación que el libro existe antes de crear el rating
- Validación que el usuario existe (opcional, dependiendo de tu implementación de usuarios)

### Estructura del Servicio de Ratings

```
LumenRatingsApi/
├── app/
│   ├── Http/Controllers/
│   │   └── RatingController.php
│   ├── Services/
│   │   ├── BookService.php
│   │   └── UserService.php
│   ├── Traits/
│   │   ├── ApiResponser.php
│   │   └── ConsumesExternalService.php
│   ├── Rating.php
│   └── Exceptions/Handler.php
├── database/
│   ├── migrations/
│   │   └── 2026_01_13_161209_create_ratings_table.php
│   └── ratings.sqlite
├── routes/web.php
└── .env
```

### Migración de Ratings

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateRatingsTable extends Migration
{
    public function up()
    {
        Schema::create('ratings', function (Blueprint $table) {
            $table->increments('id');
            $table->integer('rating')->unsigned(); // 1-5 rating
            $table->integer('book_id')->unsigned();
            $table->integer('user_id')->unsigned();
            $table->timestamps();

            // Unique index for book_id + user_id to prevent duplicate ratings
            $table->unique(['book_id', 'user_id']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('ratings');
    }
}
```

### Modelo Rating

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Rating extends Model
{
    protected $fillable = [
        'rating',
        'book_id',
        'user_id'
    ];

    protected $casts = [
        'rating' => 'integer',
        'book_id' => 'integer',
        'user_id' => 'integer'
    ];
}
```

### RatingController

```php
<?php

namespace App\Http\Controllers;

use App\Rating;
use App\Services\BookService;
use App\Services\UserService;
use App\Traits\ApiResponser;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class RatingController extends Controller
{
    use ApiResponser;

    public $bookService;
    public $userService;

    public function __construct(BookService $bookService, UserService $userService)
    {
        $this->bookService = $bookService;
        $this->userService = $userService;
    }

    public function index()
    {
        $ratings = Rating::all();
        return $this->successResponse($ratings);
    }

    public function store(Request $request)
    {
        // Validar que el libro existe
        try {
            $this->bookService->obtainBook($request->book_id);
        } catch (\Exception $e) {
            return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
        }

        // Validar que el usuario existe (opcional)
        try {
            $this->userService->obtainUser($request->user_id);
        } catch (\Exception $e) {
            return $this->errorResponse('The user does not exist', Response::HTTP_NOT_FOUND);
        }

        // Validar datos de entrada
        $rules = [
            'rating' => 'required|integer|min:1|max:5',
            'book_id' => 'required|integer|min:1',
            'user_id' => 'required|integer|min:1',
        ];

        $this->validate($request, $rules);

        try {
            $rating = Rating::create($request->all());
            return $this->successResponse($rating, Response::HTTP_CREATED);
        } catch (\Illuminate\Database\QueryException $e) {
            // Manejar el caso donde el usuario ya calificó este libro
            if ($e->getCode() == 23000) { // Integrity constraint violation
                return $this->errorResponse('User has already rated this book', Response::HTTP_CONFLICT);
            }
            throw $e;
        }
    }

    public function show($rating)
    {
        $rating = Rating::findOrFail($rating);
        return $this->successResponse($rating);
    }

    public function update(Request $request, $rating)
    {
        $rating = Rating::findOrFail($rating);

        // Validar que el libro existe si se está cambiando
        if ($request->has('book_id')) {
            try {
                $this->bookService->obtainBook($request->book_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        // Validar que el usuario existe si se está cambiando
        if ($request->has('user_id')) {
            try {
                $this->userService->obtainUser($request->user_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The user does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        $rules = [
            'rating' => 'integer|min:1|max:5',
            'book_id' => 'integer|min:1',
            'user_id' => 'integer|min:1',
        ];

        $this->validate($request, $rules);

        $rating->fill($request->all());

        if ($rating->isClean()) {
            return $this->errorResponse('At least one value must change', Response::HTTP_UNPROCESSABLE_ENTITY);
        }

        try {
            $rating->save();
            return $this->successResponse($rating);
        } catch (\Illuminate\Database\QueryException $e) {
            if ($e->getCode() == 23000) {
                return $this->errorResponse('This update would create a duplicate rating', Response::HTTP_CONFLICT);
            }
            throw $e;
        }
    }

    public function destroy($rating)
    {
        $rating = Rating::findOrFail($rating);
        $rating->delete();
        return $this->successResponse($rating);
    }

    /**
     * Get ratings for a specific book
     */
    public function getBookRatings($bookId)
    {
        // Validar que el libro existe
        try {
            $this->bookService->obtainBook($bookId);
        } catch (\Exception $e) {
            return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
        }

        $ratings = Rating::where('book_id', $bookId)->get();

        // Calcular estadísticas
        $stats = [
            'book_id' => $bookId,
            'total_ratings' => $ratings->count(),
            'average_rating' => $ratings->avg('rating'),
            'ratings' => $ratings
        ];

        return $this->successResponse($stats);
    }

    /**
     * Get ratings by a specific user
     */
    public function getUserRatings($userId)
    {
        // Validar que el usuario existe
        try {
            $this->userService->obtainUser($userId);
        } catch (\Exception $e) {
            return $this->errorResponse('The user does not exist', Response::HTTP_NOT_FOUND);
        }

        $ratings = Rating::where('user_id', $userId)->get();
        return $this->successResponse($ratings);
    }
}
```

### Servicios para Consumir otros Microservicios

#### BookService.php
```php
<?php

namespace App\Services;

use App\Traits\ConsumesExternalService;

class BookService
{
    use ConsumesExternalService;

    public $baseUri;
    public $secret;

    public function __construct()
    {
        $this->baseUri = env('BOOKS_SERVICE_BASE_URL');
        $this->secret = env('BOOKS_SERVICE_SECRET');

        if (empty($this->baseUri)) {
            throw new \RuntimeException('BOOKS_SERVICE_BASE_URL is not configured in .env file');
        }
    }

    public function obtainBook($book)
    {
        return $this->performRequest('GET', "/books/{$book}");
    }
}
```

#### UserService.php
```php
<?php

namespace App\Services;

use App\Traits\ConsumesExternalService;

class UserService
{
    use ConsumesExternalService;

    public $baseUri;
    public $secret;

    public function __construct()
    {
        $this->baseUri = env('USERS_SERVICE_BASE_URL');
        $this->secret = env('USERS_SERVICE_SECRET');

        if (empty($this->baseUri)) {
            throw new \RuntimeException('USERS_SERVICE_BASE_URL is not configured in .env file');
        }
    }

    public function obtainUser($user)
    {
        return $this->performRequest('GET', "/users/{$user}");
    }
}
```

### Configuración de Variables de Entorno

Crea el archivo `LumenRatingsApi/.env`:

```env
APP_NAME=LumenRatingsApi
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8004
APP_TIMEZONE=UTC

DB_CONNECTION=sqlite
DB_DATABASE=/ruta/completa/a/LumenRatingsApi/database/ratings.sqlite

# URLs de otros servicios que consumiremos
BOOKS_SERVICE_BASE_URL=http://localhost:8002
USERS_SERVICE_BASE_URL=http://localhost:8001

LOG_CHANNEL=stack
```

### Rutas del Servicio de Ratings

Edita `routes/web.php`:

```php
<?php

$router->get('/ratings', 'RatingController@index');
$router->post('/ratings', 'RatingController@store');
$router->get('/ratings/{rating}', 'RatingController@show');
$router->put('/ratings/{rating}', 'RatingController@update');
$router->patch('/ratings/{rating}', 'RatingController@update');
$router->delete('/ratings/{rating}', 'RatingController@destroy');

// Rutas adicionales para obtener ratings por libro y usuario
$router->get('/books/{bookId}/ratings', 'RatingController@getBookRatings');
$router->get('/users/{userId}/ratings', 'RatingController@getUserRatings');
```

### Integración con el Gateway

#### Configuración en el Gateway

Agrega al archivo `LumenGatewayApi/config/services.php`:

```php
return [
    'authors' => [
        'base_uri' => env('AUTHORS_SERVICE_BASE_URL'),
        'secret' => env('AUTHORS_SERVICE_SECRET'),
    ],

    'books' => [
        'base_uri' => env('BOOKS_SERVICE_BASE_URL'),
        'secret' => env('BOOKS_SERVICE_SECRET'),
    ],

    'reviews' => [
        'base_uri' => env('REVIEWS_SERVICE_BASE_URL'),
        'secret' => env('REVIEWS_SERVICE_SECRET'),
    ],

    'ratings' => [
        'base_uri' => env('RATINGS_SERVICE_BASE_URL'),
        'secret' => env('RATINGS_SERVICE_SECRET'),
    ],
];
```

#### Variables de entorno en `LumenGatewayApi/.env`:

```env
# Ratings Service Configuration
RATINGS_SERVICE_BASE_URL=http://localhost:8004
RATINGS_SERVICE_SECRET=
```

#### RatingService en el Gateway

Crea `LumenGatewayApi/app/Services/RatingService.php`:

```php
<?php

namespace App\Services;

use App\Traits\ConsumesExternalService;

class RatingService
{
    use ConsumesExternalService;

    public $baseUri;
    public $secret;

    public function __construct()
    {
        $this->baseUri = config('services.ratings.base_uri');
        $this->secret = config('services.ratings.secret');

        if (empty($this->baseUri)) {
            throw new \RuntimeException('RATINGS_SERVICE_BASE_URL is not configured in .env file');
        }
    }

    public function obtainRatings()
    {
        return $this->performRequest('GET', '/ratings');
    }

    public function createRating($data)
    {
        return $this->performRequest('POST', '/ratings', $data);
    }

    public function obtainRating($rating)
    {
        return $this->performRequest('GET', "/ratings/{$rating}");
    }

    public function editRating($data, $rating)
    {
        return $this->performRequest('PUT', "/ratings/{$rating}", $data);
    }

    public function deleteRating($rating)
    {
        return $this->performRequest('DELETE', "/ratings/{$rating}");
    }

    public function obtainBookRatings($bookId)
    {
        return $this->performRequest('GET', "/books/{$bookId}/ratings");
    }

    public function obtainUserRatings($userId)
    {
        return $this->performRequest('GET', "/users/{$userId}/ratings");
    }
}
```

#### RatingController en el Gateway

Crea `LumenGatewayApi/app/Http/Controllers/RatingController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Traits\ApiResponser;
use App\Services\RatingService;
use App\Services\BookService;
use App\Services\AuthorService;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class RatingController extends Controller
{
    use ApiResponser;

    public $ratingService;
    public $bookService;
    public $authorService;

    public function __construct(RatingService $ratingService, BookService $bookService, AuthorService $authorService)
    {
        $this->ratingService = $ratingService;
        $this->bookService = $bookService;
        $this->authorService = $authorService;
    }

    public function index()
    {
        return $this->successResponse($this->ratingService->obtainRatings());
    }

    public function store(Request $request)
    {
        // Validar que el libro existe
        if ($request->has('book_id')) {
            try {
                $this->bookService->obtainBook($request->book_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        // Validar que el usuario existe
        if ($request->has('user_id')) {
            try {
                $this->authorService->obtainAuthor($request->user_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The user does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        return $this->successResponse(
            $this->ratingService->createRating($request->all()),
            Response::HTTP_CREATED
        );
    }

    public function show($rating)
    {
        return $this->successResponse($this->ratingService->obtainRating($rating));
    }

    public function update(Request $request, $rating)
    {
        // Validar que el libro existe si se está actualizando
        if ($request->has('book_id')) {
            try {
                $this->bookService->obtainBook($request->book_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The book does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        // Validar que el usuario existe si se está actualizando
        if ($request->has('user_id')) {
            try {
                $this->authorService->obtainAuthor($request->user_id);
            } catch (\Exception $e) {
                return $this->errorResponse('The user does not exist', Response::HTTP_NOT_FOUND);
            }
        }

        return $this->successResponse($this->ratingService->editRating($request->all(), $rating));
    }

    public function destroy($rating)
    {
        return $this->successResponse($this->ratingService->deleteRating($rating));
    }

    public function getBookRatings($bookId)
    {
        return $this->successResponse($this->ratingService->obtainBookRatings($bookId));
    }

    public function getUserRatings($userId)
    {
        return $this->successResponse($this->ratingService->obtainUserRatings($userId));
    }
}
```

#### Rutas en el Gateway

Agrega a `LumenGatewayApi/routes/web.php`:

```php
/**
 * Ratings routes
 */
$router->get('/ratings', 'RatingController@index');
$router->post('/ratings', 'RatingController@store');
$router->get('/ratings/{rating}', 'RatingController@show');
$router->put('/ratings/{rating}', 'RatingController@update');
$router->patch('/ratings/{rating}', 'RatingController@update');
$router->delete('/ratings/{rating}', 'RatingController@destroy');

// Rutas adicionales
$router->get('/books/{bookId}/ratings', 'RatingController@getBookRatings');
$router->get('/users/{userId}/ratings', 'RatingController@getUserRatings');
```

### Endpoints Disponibles

Una vez integrado con el Gateway, los endpoints serán:

- `GET http://localhost:8000/ratings` - Listar todas las calificaciones
- `POST http://localhost:8000/ratings` - Crear una calificación
- `GET http://localhost:8000/ratings/{id}` - Obtener una calificación específica
- `PUT http://localhost:8000/ratings/{id}` - Actualizar una calificación
- `DELETE http://localhost:8000/ratings/{id}` - Eliminar una calificación
- `GET http://localhost:8000/books/{bookId}/ratings` - Obtener calificaciones de un libro
- `GET http://localhost:8000/users/{userId}/ratings` - Obtener calificaciones de un usuario

### Inicio del Servicio

```bash
cd LumenRatingsApi
php -S localhost:8004 -t public
```

---

## Pruebas y Validación

### 1. Probar el Microservicio Directamente

```bash
# Crear una reseña
curl -X POST http://localhost:8003/reviews \
  -H "Content-Type: application/json" \
  -d '{
    "comment": "Excelente libro, muy recomendado",
    "rating": 5,
    "book_id": 1
  }'

# Listar todas las reseñas
curl http://localhost:8003/reviews

# Obtener una reseña específica
curl http://localhost:8003/reviews/1
```

### 2. Probar a través del Gateway

```bash
# Crear una reseña a través del Gateway
curl -X POST http://localhost:8000/reviews \
  -H "Content-Type: application/json" \
  -d '{
    "comment": "Muy buena lectura",
    "rating": 4,
    "book_id": 1
  }'

# Listar reseñas a través del Gateway
curl http://localhost:8000/reviews
```

### 3. Validar Manejo de Errores

```bash
# Intentar crear una reseña con un libro inexistente
curl -X POST http://localhost:8000/reviews \
  -H "Content-Type: application/json" \
  -d '{
    "comment": "Test",
    "rating": 5,
    "book_id": 99999
  }'

# Debe retornar un error 404
```

### 4. Scripts de Prueba

#### Script de Prueba para Reviews

Crea un archivo `test_reviews.sh`:

```bash
#!/bin/bash

GATEWAY_URL="http://localhost:8000"

echo "=== PRUEBAS DEL SERVICIO DE REVIEWS ==="
echo ""

echo "1. Crear una reseña..."
curl -X POST $GATEWAY_URL/reviews \
  -H "Content-Type: application/json" \
  -d '{"comment":"Excelente libro","rating":5,"book_id":1}'
echo ""
echo ""

echo "2. Listar todas las reseñas..."
curl $GATEWAY_URL/reviews
echo ""
echo ""

echo "3. Intentar crear reseña con libro inexistente..."
curl -X POST $GATEWAY_URL/reviews \
  -H "Content-Type: application/json" \
  -d '{"comment":"Test","rating":5,"book_id":99999}'
echo ""
echo ""

echo "=== FIN DE PRUEBAS DE REVIEWS ==="
```

#### Script de Prueba para Ratings

Crea un archivo `test_ratings.sh`:

```bash
#!/bin/bash

GATEWAY_URL="http://localhost:8000"

echo "=== PRUEBAS DEL SERVICIO DE RATINGS ==="
echo ""

echo "1. Crear una calificación..."
curl -X POST $GATEWAY_URL/ratings \
  -H "Content-Type: application/json" \
  -d '{"rating":5,"book_id":1,"user_id":1}'
echo ""
echo ""

echo "2. Listar todas las calificaciones..."
curl $GATEWAY_URL/ratings
echo ""
echo ""

echo "3. Obtener calificaciones de un libro..."
curl $GATEWAY_URL/books/1/ratings
echo ""
echo ""

echo "4. Intentar crear calificación duplicada (debe fallar)..."
curl -X POST $GATEWAY_URL/ratings \
  -H "Content-Type: application/json" \
  -d '{"rating":4,"book_id":1,"user_id":1}'
echo ""
echo ""

echo "5. Intentar crear calificación con libro inexistente..."
curl -X POST $GATEWAY_URL/ratings \
  -H "Content-Type: application/json" \
  -d '{"rating":5,"book_id":99999,"user_id":1}'
echo ""
echo ""

echo "6. Intentar crear calificación con usuario inexistente..."
curl -X POST $GATEWAY_URL/ratings \
  -H "Content-Type: application/json" \
  -d '{"rating":5,"book_id":1,"user_id":99999}'
echo ""
echo ""

echo "=== FIN DE PRUEBAS DE RATINGS ==="
```

Ejecuta los scripts:

```bash
chmod +x test_reviews.sh test_ratings.sh
bash test_reviews.sh
bash test_ratings.sh
```

---

## Mejores Prácticas

### 1. Validación de Datos

- ✅ Siempre valida los datos de entrada en el controlador
- ✅ Valida que los recursos externos existan antes de crear relaciones
- ✅ Usa reglas de validación claras y específicas

### 2. Manejo de Errores

- ✅ Captura excepciones al consumir otros servicios
- ✅ Retorna mensajes de error claros y útiles
- ✅ Usa códigos HTTP apropiados (404, 422, 500, etc.)

### 3. Estructura de Respuestas

- ✅ Usa el trait `ApiResponser` para respuestas consistentes
- ✅ Formato estándar: `{"data": ...}` para éxito, `{"error": ..., "code": ...}` para errores

### 4. Configuración

- ✅ Usa variables de entorno para URLs de servicios
- ✅ Valida que las configuraciones estén presentes al iniciar
- ✅ Documenta las variables de entorno necesarias

### 5. Comunicación entre Servicios

- ✅ Usa HTTP REST para comunicación síncrona
- ✅ Implementa timeouts para evitar bloqueos
- ✅ Maneja errores de red apropiadamente

### 6. Base de Datos

- ✅ Cada servicio tiene su propia base de datos
- ✅ No compartas bases de datos entre servicios
- ✅ Usa migraciones para versionar el esquema

---

## Ejercicios Prácticos

### Ejercicio 1: Servicio de Comentarios

Crea un servicio de Comentarios que:
- Permita comentarios cortos en libros (máximo 140 caracteres, estilo Twitter)
- Valide que el libro existe antes de crear un comentario
- Permita múltiples comentarios por usuario/libro
- Incluya timestamps para ordenar comentarios cronológicamente
- Se integre con el Gateway

### Ejercicio 2: Servicio de Favoritos (Wishlist)

Crea un servicio de Wishlist que:
- Permita a los usuarios agregar libros a su lista de deseos
- Valide que el libro existe
- Consuma información del servicio de Books para mostrar detalles
- Permita agregar/quitar libros de la wishlist
- Se integre con el Gateway

### Ejercicio 3: Servicio de Recommendations

Crea un servicio de Recommendations que:
- Genere recomendaciones basadas en ratings y reviews
- Consuma información de Reviews y Books
- Retorne libros recomendados

---

## Recursos Adicionales

- [Documentación de Laravel Lumen](https://lumen.laravel.com/docs)
- [Documentación de Guzzle HTTP](https://docs.guzzlephp.org/)
- [Arquitectura del Proyecto](arquitectura.md)
- [README Principal](README.md)

---

## Preguntas Frecuentes

### ¿Puedo crear relaciones directas entre bases de datos?

No. En arquitectura de microservicios, cada servicio tiene su propia base de datos. Las relaciones se manejan mediante validaciones HTTP entre servicios.

### ¿Cómo manejo transacciones distribuidas?

Las transacciones distribuidas son complejas en microservicios. Considera usar patrones como Saga o Event Sourcing para mantener consistencia eventual.

### ¿Puedo usar el mismo puerto para múltiples servicios?

No. Cada microservicio debe ejecutarse en un puerto diferente para evitar conflictos.

### ¿Cómo escalo un microservicio específico?

Puedes escalar cada microservicio independientemente. El Gateway puede distribuir la carga entre múltiples instancias del mismo servicio usando un load balancer.

---

**¡Felicitaciones!** 🎉

Has aprendido a crear y integrar un nuevo microservicio en la arquitectura. Continúa experimentando y mejorando tus habilidades con microservicios.
