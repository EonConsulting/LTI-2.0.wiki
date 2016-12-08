The Tool Consumer must implement a Tool Launch Service.   This service takes an LTI Link as input and produces an LTI Message encoded as an HTML Form.  The typical workflow for launching a Tool can be summarized by the following sequence of events:

1. * An end user (typically an Instructor or Learner) clicks on an LTI Link within the Tool Consumer web site.
2. * The browser sends an HTTP request to the Tool Launch Service within the Tool Consumer.  This request identifies the LTI Link that was clicked.
3. * The Tool Launch Service constructs an HTML Form that represents the message that should be sent to the Tool Provider.
4. * The HTML Form is loaded into the browser and auto-submitted to the appropriate Message Handler within the Tool Provider system.
For a more complete discussion of this use case, see [LTI, 14 MSF].

![HTTP request ](https://s30.postimg.org/62yv4nbj5/toto.png)