# Decision making

This page is to describe the thought processes about why the project is in this shape.

## Feature folders

MVC had some great concepts of separation of concerns, however they did it at a horizontal level instead of a vertical level.  E.g. all controllers in one folder, all views in another folder.  The problem with horizontal separation is that it makes feature development sparse.  You have to constantly navigate between large bucket folders of files to find the thing you are looking for.

Feature folders takes a more vertical (or feature) based approached.  Put all the things that are relevant to a feature in the same folder.  This makes the navigation aspect less of a burden and feels more intuitive.

To achieve this, you need to override the razor view engine's search locations (FeatureViewLocationRazorViewEngine), and also controller location (ActionPerControllerFactory).

Both of these parts are configured within the application start (Global.asax):

    SetControllerFactoryToActionPerControllerFactory(container);

    SetViewEngineToFeatureFolderStructure();

## Action Per Controller

Action per controller means you are only dealing with the GET/POST parts of any action.  The reason for this is it keeps the controllers less bloated, and usually translates one to one with business conversations or domain interactions.

Here is an example:

        private readonly BrewContext _context;

        public AddBrewController(BrewContext context)
        {
            _context = context;
        }

        public ActionResult Add()
        {
            return View();
        }

        [HttpPost]
        public ActionResult Add(AddBrewViewModel model)
        {
            if (!ModelState.IsValid)
                return View(model);

            var brewToAdd = new Domain.Brew(model.Name);

            _context.Set<Domain.Brew>().Add(brewToAdd);
            _context.SaveChanges();

            return RedirectToAction("Index", "Home");
        }