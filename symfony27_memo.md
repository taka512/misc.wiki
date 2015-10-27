# Symfony 2.7のメモ

## インストール


```
# symfonyコマンドインストール
$ sudo curl -LsS http://symfony.com/installer -o /usr/local/bin/symfony
$ sudo chmod a+x /usr/local/bin/symfony

# プロジェクトのディレクトリ作成
symfony new my_project_name lts

```


## controller


```
use Symfony\Component\HttpFoundation\JsonResponse;

class LuckyController
{
    // ...

    /**
     * @Route("/api/lucky/number")
     */
    public function apiNumberAction()
    {
        $data = array(
            'lucky_number' => rand(0, 100),
        );

        // calls json_encode and sets the Content-Type header
        return new JsonResponse($data);
    }
}


class LuckyController extends Controller
{
    /**
     * @Route("/lucky/number/{count}")
     */
    public function numberAction($count)
    {
        // ...
        $numbersList = implode(', ', $numbers);
 
        return $this->render(
            'lucky/number.html.twig',
            array('luckyNumberList' => $numbersList)
       );
    }

    // ...
}
```


## session


```
use Symfony\Component\HttpFoundation\Request;

public function indexAction(Request $request)
{
    $session = $request->getSession();

    // store an attribute for reuse during a later user request
    $session->set('foo', 'bar');

    // get the attribute set by another controller in another request
    $foobar = $session->get('foobar');

    // use a default value if the attribute doesn't exist
    $filters = $session->get('filters', array());
}

# flash message

        $this->addFlash(
            'notice',
            'Your changes were saved!'
        );


```


## Routing

```
// src/AppBundle/Controller/BlogController.php
/**
 * @Route("/blog/{page}", defaults={"page": 1}, requirements={
 *     "page": "\d+"
 * })
 * @Method("GET")
 */
public function indexAction($page)
{
    // ...
}

     * @Route(
     *     "/articles/{_locale}/{year}/{title}.{_format}",
     *     defaults={"_format": "html"},
     *     requirements={
     *         "_locale": "en|fr",
     *         "_format": "html|rss",
     *         "year": "\d+"
     *     }
     * )
     */
    public function showAction($_locale, $year, $title)
    {
    }

```

アプリ内でURLを生成

```
$params = $this->get('router')->match('/blog/my-blog-post');
// array(
//     'slug'        => 'my-blog-post',
//     '_controller' => 'AppBundle:Blog:show',
// )

$uri = $this->get('router')->generate('blog_show', array(
    'slug' => 'my-blog-post'
));

$url = $this->generateUrl(
    'blog_show',
     array('slug' => 'my-blog-post')
);
```


# template

```
Global Template Variables¶

During each request, Symfony will set a global template variable app in both Twig and PHP template engines by default. The app variable is a GlobalVariables instance which will give you access to some application specific variables automatically:

app.security
The security context.
app.user
The current user object.
app.request
The request object.
app.session
The session object.
app.environment
The current environment (dev, prod, etc).
app.debug
True if in debug mode. False otherwise.
```

# doctrine

詳しくは下記

https://symfony.com/doc/current/book/doctrine.html

entityの定義の例

```
/**
 * User
 *
 * @ORM\Table()
 * @ORM\Entity(repositoryClass="Taka512\AppBundle\Repository\UserRepository")
 * @ORM\HasLifecycleCallbacks()
 */
class User
{
    /**
     * @ORM\Column(type="integer")
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    protected $id;

    /**
     * @ORM\Column(type="string", length=100)
     */
    protected $name;

    /**
     * @ORM\Column(type="decimal", scale=2)
     */
    protected $price;

    /**
     * @ORM\Column(type="text")
     */
    protected $description;

    /**
     * @var datetime
     *
     * @ORM\Column(name="created", type="datetime")
     */
    private $created;

    /**
     * @var datetime
     *
     * @ORM\Column(name="updated", type="datetime")
     */
    private $updated;

    /**
     * @ORM\PrePersist
     */
    public function setCreatedValue()
    {
        $this->created = new \DateTime();
        $this->updated = new \DateTime();
    }

    /**
     * @ORM\PreUpdate
     */
    public function setUpdatedValue()
    {
        $this->updated = new \DateTime();
    }
```


カラムタイプ

http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/basic-mapping.html#property-mapping

データ操作


```
# 保存
$product = new Product();
$product->setName('A Foo Bar');
$product->setPrice('19.99');
$product->setDescription('Lorem ipsum dolor');

$em = $this->getDoctrine()->getManager();

$em->persist($product);
$em->flush();

# 複数を保存

$category = new Category();
$category->setName('Main Products');
$product = new Product();
$product->setName('Foo');
// relate this product to the category
$product->setCategory($category);

$em = $this->getDoctrine()->getManager();
$em->persist($category);
$em->persist($product);
$em->flush();

# 検索
$product = $this->getDoctrine()
    ->getRepository('AppBundle:Product')
    ->find($id);

// query by the primary key (usually "id")
$product = $repository->find($id);

// dynamic method names to find based on a column value
$product = $repository->findOneById($id);
$product = $repository->findOneByName('foo');

// find *all* products
$products = $repository->findAll();

// find a group of products based on an arbitrary column value
$products = $repository->findByPrice(19.99);

// query for one product matching by name and price
$product = $repository->findOneBy(
    array('name' => 'foo', 'price' => 19.99)
);

// query for all products matching the name, ordered by price
$products = $repository->findBy(
    array('name' => 'foo'),
    array('price' => 'ASC')
);

# limit指定
$product = $query->setMaxResults(1)->getOneOrNullResult();

# 検索して保存
$em = $this->getDoctrine()->getManager();
$product = $em->getRepository('AppBundle:Product')->find($id);

$product->setName('New product name!');
$em->flush();

# 削除
$em->remove($product);
$em->flush();
```


# test

テストは下記を参照

https://symfony.com/doc/current/book/testing.html

# form


https://symfony.com/doc/current/book/forms.html

form

```
$form = $this->createFormBuilder($user)
      ->add('name', 'text')
      ->add('password', 'text')
      ->add('salt', 'text')
      ->add('save', 'submit', array('label' => '登録'))
      ->getForm();

$form->handleRequest($request);
if ($form->isValid()) {
   $user = $form->getData();
   $em = $this->getDoctrine()->getManager();
   $em->persist($user);
   $em->flush();
}
return $this->render('user/signup.html.twig', array(
            'form' => $form->createView(),
));
```


template

```
# form 1
{{ form_start(form, {'action': path('user_signup'), 'method': 'POST'}) }}
{{ form_widget(form) }}
{{ form_end(form) }}

# form 2
{{ form_start(form) }}
{{ form_errors(form) }}

<div>
  {{ form_label(form.task) }}
  {{ form_errors(form.task) }}
  {{ form_widget(form.task) }}
</div>

<div>
  {{ form_label(form.dueDate) }}
  {{ form_errors(form.dueDate) }}
  {{ form_widget(form.dueDate) }}
</div>

<div>
  {{ form_widget(form.save) }}
</div>

{{ form_end(form) }}
```



EncoderAwareInterface