In this example componentFactory supplied with findMap object. It's a special object used to mock component.find() call.
Here component.find('numberOfGuests'); returns null and no component.get method will be called.
## Spec code
```
it('should bail out if no guests amount input available', () => {
  const component = componentFactory({
    findMap: {numberOfGuests: null}
  });
  helper.setupGuestsInput(component);
  expect(component.get).to.have.not.been.called;
})
```
## Tested code
```
setupGuestsInput: function(component, ticket) {
  var cmp = component.find('numberOfGuests');
  if (!cmp) {
    return;
  }
  if (!ticket) {
    // Attendee has no ticket type associated
 component.find('rsvpAttendee').set('v.disabled', true);
    return;
  }

  var attendeeObj = component.get('v.attendeeObj');
  var max = attendeeObj.maxGuestsAllowed || 0;

  // If waitlist for ticket type is disabled, check ticketsRemaining
 if (!ticket.waitlistEnabled) {
    var ticketsRemaining = ticket.ticketsRemaining - 1;
    if (max > ticketsRemaining) {
      max = ticketsRemaining;
    }
    if (max < 0) {
      max = 0;
    }
  }
  if (max > 20) {
      max = 20;
  }

  var pickListOptions = _.map(_.range(max + 1), function(num) {
    return {label: num + '', value: num};
  });

  component.find('numberOfGuests').setSelectOptions(pickListOptions, 0);
},
```