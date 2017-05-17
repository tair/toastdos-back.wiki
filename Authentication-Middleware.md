### Overview
Express lets us route a request through an arbitrary number of middlewares, so we take a modular approach when writing them. There is nothing technically different between a middleware and an endpoint. The only operative difference is that we use `next()` to move onto the next handler, rather than calling `res(...)` which sends a response.

Consider the following route:
```JS
router.post(
	'/',
	authenticationMiddleware.validateAuthentication,
	authenticationMiddleware.requireResearcher,
	submissionController.submitGenesAndAnnotations
);
```
The first parameter is the route, then every subsequent parameter is a request handler. We treat everything between the first and last parameter as middleware. This route setup means any user who wants to "submit genes and annotations" must have valid authentication, and also be a Researcher.

### Middlewares
- `validateAuthentication` verifies that the JWT given in the request is valid and not out of date. It also verifies that the user ID packed into the JWT exists in our system. Since we need to fetch the user to do this check anyway, we attach the user to the request object so it is available to subsequent controllers (this is why `req.user` works).
- `requireResearcher` - Verifies that the requesting user has the Researcher role.
- `requireCurator` - Verifies that the requesting user has the Curator role.