## Similarities

With its XSLT conversions of the OpenERP XML forms into Ruby [simple_form](https://github.com/plataformatec/simple_form) forms, Aktooor looks a bit like a full blown OpenERP web client in Ruby. See https://github.com/akretion/aktooor/tree/master/app/views/xslt

Indeed, once you mount the Aktooor engine (here on the 'aktooor' path), in your Rails app, you can see OpenERP equivalent simple_form screen by browsing /aktooor/model-name where you will replace the '.' (dots) of the OpenERP model name by '-' (hyphens) which provides better URL's. Hopefully an Heroku app will soon demo it.

You can even go further by adding the tree menu helper in your Rails app and possibly a Devise authentication.

## Limits

However, at this stage, the purpose of Aktooor is not to re-create a full blown OpenERP web client. Indeed that would be too much work with too much little implementation details and OpenERP web client works and has now a pretty decent technology so that would be useless.

## The real motivation behind Aktooor

The real motivation behind Aktooor lies elsewhere: the ability to efficiently create Ruby forms for OpenERP, specially for safe authenticated users, with the maximum freedom the Rails ecosystem allows. **That is Aktooor is for building highly customized Ruby front-ends to OpenERP, trading the RAD efficiency of the OpenERP back-end dev for maximum flexibility instead.**

In fact, the reason Aktooor emulates OpenERP web-client on the surface is mostly for testing purposes: to ensure that all possible fields and widgets can properly be transposed in the simple_form API.

And yes, OpenERP v8 comes with some new web capabilities, but you have to bare in mind that these are quite young, have very little mind share as a general purpose a web-framework (unlike Rails), get relatively little investment (AGPL, doesn't run many fortune 500 unlike Rails), relatively little peer review for the web-modules and easily put your OpenERP security at risk by putting your sensitive ERP data on the same runtime as your public facing front-end. In the past, many so called innovations from OpenERP proved to become abandoned ideas later, so I encourage you to take a step back from the marketing.

## Perspectives

That being said, contributions are welcome to improve the ability of Aktooor to mimic the OpenERP web-client behavior. For instance, this is very welcome to try to improve the XSLT transformations.

Eventually, an other possible outcome for Aktooor would be to serve as foundation for a Tryton (OpenERP fork) web-client too. Indeed, it should probably not take more than around 300 lines of code of adapter to port what what we have today with Aktooor for OpenERP for Tryton instead. If you are interested in such project, please contact me (Raphaël Valyi) to get some guidelines and so I alter the Ooor/Aktooor stack wherever needed to achieve enough flexibility for this.

While competing with OpenERP web-client is pointless as I explained, for Tryton the outcome may be different because Tryton had little investment on web-client so far and because Tryton codebase tend to be better (it has other shortcomings though), so it may make the task of getting a complet web-client easier.

## Trade-offs for client side evaluations, validations and events

While we may want to extend Ooor features, it's important to understand that there are a few legacy things OpenERP web client does that we don't want to do in Aktooor because we prefer do use the Rails way in our Aktooor front-ends until eventually OpenERP evolve enough so that it becomes more reasonable to converge with its way of doing things.

Specifically, the main things that may miss the most in Aktooor today if you wanted to use it as an alternative OpenERP web-client would be:

1. client side evaluations of contexts and domains. The thing is, in OpenERP, even in v8 this is still very hacky: OpenERP use a fat "pyjs" library to interpret python expressions in the Browser. In Aktooor we however want to stay away from that in the sake of code sanity. If you want to extend dynamic client side evaluations of Python context or domains, please consider round-tripping to the OpenERP server instead (yes this will be slower but so much easier to maintain).
In the future, hopefully OpenERP will move away for these evil legacy python evals in Javascript and eventually we may converge to the same technology (the valid approach is to translate the server language to Javascript such as Ruby apps do with execjs).

2. client side validations may have the same dependencies to a pseudo python runtime and we may wait the same evolutions from OpenERP before trying to converge. That being said that would be cool to extend basic dynamic validations to HTML 5 validation if there is a nice maintained library for doing it with Rails or simple_form.

3. Ajax events, that is OpenERP on_change events are yet an other thing OpenERP where OpenERP is very "funky" unfortunately. The issue is mostly that the OpenERP modules pass their Ajax arguments in a positional way instead of as an extensible hash of values, creating extensibility challenges. The other negative point is the declaration of these Ajax events methods is done inside XML of the view, nowhere in the models(unlike the Tryton fork). That means inferring these events implies parsing XML and the Python signatures of these methods. Again, this is something we want to stay away from in Aktooor.
The good news is OpenERP v8 is finally working around this. But apparently despite a new API, we will still need to wait v9 or later to get the module to actually use that new API.