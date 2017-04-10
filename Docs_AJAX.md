# Ajax Usage
> NOTE: All Ajax calls are in the JS files under the directory `root/static/js/components/Requests`

* In Login Page
    * POST service/api/register/
       * Used when the registration form is completed and submitted
    * POST service/obtain-auth-token/
       * Used when the login button is pressed

* In Stream Page
    * GET server/api/me/
        * Used right after entering the page, to store info about the logged in user at client side
    * GET server/api/author/posts/
        * Used
