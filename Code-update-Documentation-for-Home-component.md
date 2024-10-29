# Managing the state update:

Before:
const { feed, saved } = useSelector((state) => state.pin);

After:
const { feed, saved, liked } = useSelector((state) => state.pin);

Reason:

The updated version gives a new state, liked, from the Redux store. This allows the component to track liked pins, adding more user-specific.

## Changes in PinGrid Component:

Before:
<PinGrid userId={userId} pins={feed} savedPins={saved} />

After:
<PinGrid userId={userId} pins={feed} savedPins={saved} likedPins={liked} />

Reason:

The new version passes the **likedPins** prop to the **PinGrid** component, enabling it to display liked pins alongside other types of pins.


### Conclusion:

The new version of the **Home** component introduces liked pin support by:

Fetching liked pins using Redux actions.
Passing liked pins to the **PinGrid** component.
