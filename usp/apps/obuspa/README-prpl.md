# prpl modifications to upstream obuspa

## 009-remove-device-security-certificate.patch

Add define REMOVE_DEVICE_SECURITY_CERTIFICATE to remove OBUSPA's own Device.Security. tree

Define REMOVE_DEVICE_SECURITY_CERTIFICATE to expose tr181-security's:
- Device.Security.Certificate.
- Device.Security.CABundle.

to obuspa and therefore to the outside world over USP.

## 010-load_agent_cert_cb.patch

Implement load_agent_cert_cb vendor hook

load_agent_cert_cb is a vendor hook (callback) already declared in
obuspa. When it is registered, it is called to load the device private
key and device certificate into the provided openssl context. It is
called by obuspa core to initialize the openssl context of all MTP
connections.

If obuspa is given the following two environment variables:
- CertificateURI
- PrivateKeyURI

register the hook, and when the hook is called, extract their values and
load the given security credentials.

Add support for pkcs#11 private key URI as well as file path.

## 016-accept-object-path-for-event-and-operationcomplete-subscriptions.patch

Accept an object path in the ReferenceList of an Event or OperationComplete subscription

[TR-181](https://usp-data-models.broadband-forum.org/tr-181-2-20-0-usp.html#D.Device:2.Device.LocalAgent.Subscription.ReferenceList)
allows an object path in `Device.LocalAgent.Subscription.{i}.ReferenceList`
for the NotifType `Event` and `OperationComplete`: all events, or all commands,
of the objects below it are then relevant for the subscription. obuspa only
accepted a path that ends in `!` or `()`, and `Device.`.

With this patch an object path is accepted for both types. A USP Service can
send a Notify for an event that it did not register in the data model of the
Broker. The Broker checks such a Notify against the permissions of the object of
the event (the obj_path of the Notify), when that object is at or below the
subscribed object path. Otherwise the Broker drops the Notify, as it did without
this patch. The Broker also drops such a Notify for a subscription on `Device.`,
and for a subscribed path with a search expression. The Broker does not evaluate
a search expression when it checks whether the object is at or below the
subscribed path.
