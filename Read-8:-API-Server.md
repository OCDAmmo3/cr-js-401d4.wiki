API Server creation definitely confused me at first, but it's making more sense now. Using postman or swagger, you can test out whether or not your get, put, post, and delete functions actually do what you'd expect them to do. Using stuff like supergoose makes it quite a bit easier to test as well.

    describe('testing api server', () => {
      it('gets 200 for a good response', () => {
        return mockRequest
          .get('/') // Expecting the home page to exist
          .expect(200)
      });
    });

This can get a fake request through supergoose, returning a response if the home page exists. If it doesn't exist, it will return as a *404*. If the server isn't setup properly, it will return as a *500*. If it exists, then the *200* will come back, and the test will pass.