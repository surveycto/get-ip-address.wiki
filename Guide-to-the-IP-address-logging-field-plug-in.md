This field plug-in provides the ability to collect the IP Address from which a web form submission is being received (although it should work in the SurveyCTO Collect app too). It collects the public IP address and should only be included if your project needs to collect IP addresses.

For instructions on how to use this field plug-in, please consult the [README file](https://github.com/surveycto/get_ip_address/blob/master/README.md) in this repository. This wiki is intended to help you understand how collecting IP addresses can be useful, and to share some relevant advice about IP addresses.

## Why collect IP Addresses?
Collecting the IP address gives a general sense of the number of submissions being received from the same source.
## Limitations of IP Addresses
The IP address can not necessarily be traced to an individual person, but to a device, proxy server or group of devices on the same network. Therefore, surveys with the same IP Address indicate that either:
1. Several individuals took the survey from within the same network
1. The same person filled in the form multiple times

As such IP addresses should be used as an approximate value for uniqueness. If you happen to have a list of specific respondents to get feedback from, there are better ways of dealing with the requirement of uniqueness. Consider using the [caseid](https://docs.surveycto.com/02-designing-forms/01-core-concepts/03y.field-types-caseid.html) field in your form designs and [custom links to pass information to forms](https://docs.surveycto.com/03-collecting-data/02-web-data-collection/03.custom-urls.html).

## Limitations
Because of how existing field plug-in support works, field plug-ins operate only while the field they are attached to is visible. Currently there is no field plug-in support for non-visible field types like the *calculate* field. 

For this reason, in order to collect an IP address, the field that uses the **get-ip-address** field plug-in must remain on screen for long enough to record the IP address. We suggest that you strategize the inclusion of this field through adding something that should be read or viewed for a few seconds in the form (for example, an informed consent statement, or a transparency statement about IP logging). It is also possible that you can make these fields *required*, like in [the sample form](https://github.com/surveycto/get-ip-address/raw/master/extras/sample_form/get_ip_address_sample.xlsx), but if IP address collection were blocked somehow, respondents may get frustrated with your form and decide not to respond.

## Security Considerations
Another consideration is security. There are different viewpoints and legal positions as to whether IP addresses could be considered PII (Personally Identifiable Information) and careful thought must be given as to how this is used. As such, it may be necessary as part of the consent process to ask the client for permission to collect their IP address, clearly explaining the intended purposes for collecting it and potentially skipping collection if they refuse.

We also provide for a hashing function that collects a hashed version of the IP address. This will allow you to collect a de-identified value of the IP address that enables you to carry out statistics on this field without storing the actual IP address.

