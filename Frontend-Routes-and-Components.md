Components are organized in the following way:
* `Root`
   * `App`
      * `Navbar`
      * (main component)
      * `Footer`

Routes in `App` that will be rendered between the `Navbar` and the `Footer`:
* `/`
   * `Splash`
* `/signup`
   * `SessionForm`
* `/login`
   * `SessionForm`
* `/users`
   * `ProfileComponent`
   * `UserTicketIndex`
      * `TicketIndexItem`
   * `UserBookmarkIndex`
      * `BookmarkIndexItem`
* `/events`
   * `EventIndex`
      * `EventIndexItem`
   * `CategoryIndex`
      * `CategoryIndexItem`
* `/events/new`
   * `EventForm`
* `/events/:eventId`
   * `EventShow`
* `/events/:eventId/edit`
   * `EventForm`
* `/tickets`
   * `TicketIndex`
      * `TicketIndexItem`