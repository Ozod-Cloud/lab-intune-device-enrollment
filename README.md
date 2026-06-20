Intune Device Enrollment Lab
This is one of my hands-on labs from the MD-102 (Microsoft 365 Certified: Endpoint Administrator Associate) practice track. I worked through a scenario in Microsoft Intune that covers the basics of getting devices ready for management - licensing, automatic enrollment, restricting personal devices, and setting up a device enrollment manager for bulk enrollment.
The scenario
The task was to prepare a tenant for device management with a few requirements:
 • Make sure a user (Aaron Nicholls) has the right licenses assigned before anything else
 • Set up Windows devices that are joined or registered to Entra ID so they enroll into Intune automatically
 • Block the Sales group from enrolling personal Android and iOS devices
 • Set up Allan Deyoung as a device enrollment manager so he can enroll up to 1,000 devices
What I did
Licensing first - before touching any enrollment settings, I checked that the user had the correct license assigned. This is something that’s easy to skip but causes enrollment to fail later if it’s missed.
Automatic enrollment - configured Intune so any Windows device that’s joined or registered to Entra ID enrolls automatically, no manual steps needed on the device side.
Enrollment restrictions - created a restriction targeting the Sales group specifically, blocking personal Android and iOS devices. This is a pretty common BYOD scenario where you want to allow corporate devices but keep personal phones/tablets out.
Device enrollment manager - went into Devices > Enrollment > Device enrollment managers and added Allan Deyoung, which bumped his enrollment limit up to 1,000 devices. Useful for bulk enrolling shared or kiosk devices without running into the normal per-user device cap.
Screenshots
Screenshots are in the /screenshots folder, numbered in the order I worked through the lab:
 1. Lab overview and prerequisites
 2. The full scenario/requirements page
 3. Confirmation that Allan Deyoung is set up as enrollment manager (1000 device limit)
 4. The step-by-step enrollment manager setup
Why this matters
This is pretty close to what an actual endpoint admin would do when onboarding a new department or rolling out managed devices - check licensing, set up auto-enrollment so it’s not a manual process every time, lock down BYOD where needed, and delegate enrollment for anyone handling bulk device setups.
