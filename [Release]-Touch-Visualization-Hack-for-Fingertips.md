By default, the Fingertips pod will only show touch visualizations when the iPhone screen is mirrored to an external display. However, fear not, touch visualizations can always be shown by simply applying the following hack:

- Run `pod install`
- Within the Xcode editor, Open up `Pods/Pods/Fingertips/MBFingerTipWindow.m`, and edit the method called ```updateFingertipsAreActive``` to the following code:

```
{
    self.active = YES;
}
```