# RootDetectionBypass

> An Android security challenge focused on root detection analysis and runtime instrumentation.

## About

RootDetectionBypass is an Android security testing lab designed for security researchers and mobile application security enthusiasts.

The application implements root detection mechanisms that restrict access to its dashboard when a rooted environment is detected.

Your objective is to investigate the application's security mechanisms, understand how its root detection works, and bypass the implemented restrictions to access the protected dashboard.

This challenge provides hands-on experience with Android application analysis and dynamic instrumentation.

## Challenge Information

| Property | Details |
|---|---|
| Application | RootDetectionBypass |
| Package Name | `com.example.rootdetectionbypass` |
| Category | Android Security |
| Difficulty | Beginner / Intermediate |
| Platform | Android |
| Focus | Root Detection, Frida, Runtime Analysis |
| Flag Format | `Flag{...}` |

## Challenge Scenario

You have installed an Android application that refuses to provide access to its dashboard.

The application detects that the device is running in a rooted environment and triggers a security restriction.

Your task is to analyze the application, investigate its root detection implementation, and find a way to bypass the restriction.

Can you get past the security check and retrieve the hidden flag?

## Objectives

- Identify the root detection mechanisms implemented in the application.
- Analyze the application's Java classes and methods.
- Understand how root detection decisions are made.
- Investigate application behavior during runtime.
- Explore dynamic instrumentation using Frida.
- Bypass the root detection restriction.
- Access the dashboard and retrieve the flag.

## Requirements

Before attempting the challenge, make sure you have:

- An Android device or emulator.
- A rooted testing environment.
- Android Debug Bridge (ADB).
- Frida and a compatible Frida server.
- Basic knowledge of Java and Android application architecture.
- Familiarity with APK analysis and dynamic instrumentation.

## Recommended Tools

| Tool | Purpose |
|---|---|
| JADX | APK decompilation and source code inspection |
| APKTool | APK resources and manifest analysis |
| Frida | Dynamic instrumentation |
| ADB | Android device interaction |
| MobSF | Mobile application security analysis |
| Burp Suite | Optional traffic inspection |

## Hints

Hints are arranged progressively. Try solving the challenge independently before revealing them.

<details>
<summary>Hint 1: Initial Reconnaissance</summary>

Start by exploring the application's structure.

Identify the classes and methods responsible for security checks. Don't immediately start hooking Android framework methods.

</details>

<details>
<summary>Hint 2: Understand the Detection Logic</summary>

Look closely at how individual root detection checks contribute to the final decision.

Boolean operators can reveal more than you might initially expect.

</details>

<details>
<summary>Hint 3: Find the Right Method</summary>

Consider whether modifying every individual detection mechanism is necessary.

Is there a central method responsible for determining the final result?

</details>

<details>
<summary>Hint 4: Runtime Instrumentation</summary>

Static analysis helps you understand the application, but dynamic analysis can help you observe and influence its runtime behavior.

Explore how Frida can be used to inspect Java methods.

</details>

<details>
<summary>Hint 5: Timing Matters</summary>

Even a correct runtime hook may not work if it is applied too late.

Think about the Android Activity lifecycle and when the application performs its security checks.

</details>

<details>
<summary>Hint 6: Investigate the UI</summary>

Passing a security check and restoring the application's normal UI state are two different things.

Observe what happens after root detection is triggered.

</details>

## Learning Outcomes

After completing this challenge, you should understand:

- Android root detection techniques.
- Java class and method enumeration.
- Static and dynamic application analysis.
- Frida Java API and method hooking.
- Runtime behavior manipulation.
- Android Activity lifecycle fundamentals.
- Main-thread execution and UI handling.
- Limitations of client-side security mechanisms.

## Challenge Rules

1. Perform testing only against this challenge application.
2. Use your own Android device or authorized emulator.
3. Do not target unrelated applications or services.
4. Avoid destructive modifications to your Android environment.
5. Share your findings responsibly.

## Security Takeaway

Root detection is commonly implemented as a client-side security control. However, an application running in an environment controlled by a tester cannot fully trust its own client-side checks.

Security-sensitive operations and authorization decisions should be enforced on the server side wherever applicable.

## Disclaimer

This application is developed strictly for educational purposes, Android security research, and authorized penetration testing.

The techniques explored in this challenge should only be used in environments where you have explicit permission.

## Flag

Successfully bypass the root detection mechanism and access the application's dashboard to retrieve the flag.

**Good luck, and happy hacking!**
