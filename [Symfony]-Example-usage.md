## This tutorial will let you understand how to properly use the trans-mapper, using Symfony as context framework (even if you can really use any framework of choice)

### The model to map
The model will be the object used inside your code. In my developer background I've previously used the `stdClass` directly using the magic getters: it has always been a pain for my eyes, as I had to implement a data validator first, and then trust the fact that the object's property was there. In this example we'll extend the `MappedModel` helper class, in order to know if the property has been set or not.

    <?php

    use GiacomoFurlan\ObjectTransmapperValidator\Model\MappedModel;
    use GiacomoFurlan\ObjectTransmapperValidator\Annotation\Validation\Validate;

    /**
     * Class RegisterUserModel
     * Model for the register user API call
     */
    class RegisterUserModel extends MappedModel
    {
        /**
         * @var string
         * @Validate(type="string")
         */
        private $firstName;

        /**
         * @var string
         * @Validate(type="string")
         */
        private $lastName;

        /**
         * We'll use a simple regex, not for real-case scenario
         * @var string
         * @Validate(type="string", regex="/[A-Za-z0-9\.-]+@[A-Za-z0-9]+\.[a-z]{2,}/")
         */
        private $email;

        /**
         * @var string
         * @Validate(type="string")
         */
        private $password;

        /**
         * @var string
         * @Validate(type="string")
         */
        private $repeatPassword;

        // Getters here (no need to set setters)
    }

### The controller
Now that we have our model, we are ready to fill it with the data which came from our HTTP request.

    <?php

    use Symfony\Bundle\FrameworkBundle\Controller\Controller;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;

    class MyJsonApiController extends Controller
    {
        /**
         * @param Request $request
         * @return JsonResponse
         */
        public function registerUser(Request $request)
        {
            $data = json_decode($request->getContent());
            if (null === $data) {
                return new JsonResponse(null, Response::BAD_REQUEST);
            }

            // Service declared in your services.yml
            // Transmapper requires the Doctrine\Common\Annotations\AnnotationReader reader
            // to properly work (don't use the SimpleReader)
            $transmapper = $this->container->get('app.service.transmapper');

            // You can alter the validation passing optional overrides, see README.md
            $model = $transmapper->map($data, RegisterUserModel::class);

            // Call your service and do your logics here
            $this->container->get('app.service.user.creator')->create($model);

            // ...

            return new JsonResponse(null, Response::NO_CONTENT);
        }
    }