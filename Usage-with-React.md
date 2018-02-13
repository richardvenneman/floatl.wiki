You can use the `componentDidMount` lifecycle hook in your components:

```javascript
import React, { Component } from "react";
import Floatl from "floatl";

class MyComponent extends Component {
  componentDidMount() {
    const floatl = new Floatl(this.floatlElement);
  }

  render() {
    return (
      <div
        className="floatl"
        ref={el => {
          this.floatlElement = el;
        }}
      >
        <label for="first_name" className="floatl__label">
          First name
        </label>
        <input
          name="first_name"
          type="text"
          className="floatl__input"
          placeholder="First name"
        />
      </div>
    );
  }
}

export default MyComponent;
```