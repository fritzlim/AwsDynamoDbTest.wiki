### Application Settings exception, Unable to store key CognitoIdentity:IdentityId:us-east-2:fc497215-b4e7-48f6-b4b4-ae4618026857, got error: Param
15 Mar 2018: To fix this error in iOS, adde the "Entitlements.plist" file under "Project properties > iOS Bundle Signing > Custom Entitlements".
This is a workaround to fix this error:
Application Settings exception, Unable to store key CognitoIdentity:IdentityId:us-east-2:fc497215-b4e7-48f6-b4b4-ae4618026857, got error: Param

See https://stackoverflow.com/a/40878342/4797855 (taken from https://stackoverflow.com/questions/39492752/xamarin-error-code-34018).
