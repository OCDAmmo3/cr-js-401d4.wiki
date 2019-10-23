React is definitely going to be useful. It makes for an easy way to implement javascript directly into your HTML, or more accurately, your HTML directly into your javascript. Along with such, you can break it down into different components.

Making use of export default <file name> and import <file name> from <file path>, makes it very easy to just render an entire page.

    render() {
      return(
        <Header />
        <Main />
        <Footer />
      )
    }

This chunk of code would be able to render a page that includes your header, main, and footer. You can then make whatever changes you'd like to those individual files, use different files to render different main sections, but the same header and footer, for different pages. You could have a nav bar inside the header, that is an import on the header file. Each page can be broken down into big chunks, and those big chunks can be moved into different files then compiled back into one big page, and presented to the user.