I thought at first that state was just a placeholder name to say, "Hey, this is the 'state' of things now, and if you change something, that's a different state." Which is true. That's kinda the point of the word. However, state isn't a placeholder. State is the variable used that is referenced using setState. Using set state you can, as we've discussed before in class, change the state of things without changing it directly, which is bad because it won't rerender. With setState, however, you can set an object in your class as state, then change anything in that using the following syntax:

    class Random extends React.Component {

    state = {
      number: 0,
    }

    handleRandom = () => {
      this.setState({ number: Math.random() * 1000 })
    }

This would make it so that every time handleRandom is activated, you'll get a new random number between 1 and 1000. You can then attach that to a render function, making it appear on the page if a button is clicked, or something is done in some way.

      render() {
        return(
          <main>
            {this.state.number}
            <button onClick={this.handleRandom}>New Random Number!</button>
          </main>
        )
      }

This would make a button on screen, and every time you click the button, you'll get a new random number. There's a lot more that goes into the render capabilities and the changes you can make with state, but this is about the simplest change you can make.