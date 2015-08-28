# This is a Datepicker create base react.
    var React = require('react');
    var DatePicker = require('DatePicker');
    
    Reack.render(<DatePicker date={ new Date() } />, document.body);

* date: default selected date
* unavailableBefore: dates are unselectable before some date
* unavailableAfter: dates are unselectable after some date
