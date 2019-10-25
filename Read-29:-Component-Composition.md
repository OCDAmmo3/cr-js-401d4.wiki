Routing for front end applications really isn't a whole lot more difficult than the back end. There are differences between the two, but for the main idea, they're the same. For implementation, you'd have something that looks like this:

    <Switch>
      <Route exact path='/' component={Home}
      <Route exact path='/catalog' component={Catalog}
      <Route exact path='/wagon' component={Wagon}
    </Switch>

This makes it so you can have a Home component, with a <main> tag that is different from the <main> tag for the Catalog and Wagon pages. With this, it does require you to install and import { Route, Switch } from 'react-router-dom'; Thus making your app capable of retrieving the parameter from the URL, and finding the route in the app, pulling in the required component to render on the page.