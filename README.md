<p align="center">
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/headers/active-directory-1.jpg" alt="Active Directory"/>
</p>

<h1>Active Directory Inside VirtualBox 💿 - Account Lockout and Password Reset</h1>
Password resets and lockouts are the single most common thing an IT support desk deals with, so this lab covers both ends of it. An account lockout policy gets built through Group Policy, an account is deliberately locked out by failing the password three times, and then it is unlocked and reset — first through the GUI, then through PowerShell. <br /> (Link Back to Main Project Contents Page is at the Bottom of this Repo)

<h2>Environments and Technologies Used</h2>

- Lenovo IdeaPad 5 Pro 16" AMD Ryzen 7, 16GB RAM
- Oracle VirtualBox
- Windows Server 2022 domain controller
- Group Policy Management Console
- Active Directory Users and Computers
- Windows PowerShell with the RSAT AD module

<h2>Operating Systems Used</h2>

- Local Windows 11 Home
- Windows Server 2022 Evaluation (Virtual Machine)
- Windows 11 (Virtual Machine, domain-joined workstation)

<h2>List of Prerequisites</h2>

- A working domain with users from Part 3
- Familiarity with GPO creation from [Part 6 - Group Policy Objects](https://github.com/wahidonchain/Group-Policy-Objects-In-Active-Directory)
- Domain administrator access

<h2>Installation, Setup, Resource Setup, Executing Functions</h2>

1. Same approach as the GPO lab — creating a new Group Policy Object from within the Group Policy Management tool, this time for account lockouts.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__1.-You-will-remember-from-our-GPO-lab-that-we-can-set-a-new-GPO-from-within-the-GP-managment-tool---this-one-will-be-for-account-lockouts.jpg" alt="Creating a new GPO for account lockout"/>
</p>
<br />

2. The policy now visible in the domain.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__2.-After-clicking-ok-on-the-popup---we-can-see-the-policy-created-in-our-domain.jpg" alt="New lockout policy created in the domain"/>
</p>
<br />

3. Right clicking the policy and navigating through to Account Lockout Policy.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__3.-r-click-the-policy---navigate-to-this-lockout-policy---account-lockout-policy.jpg" alt="Navigating to Account Lockout Policy"/>
</p>
<br />

4. Opening it.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__4.-r-click-account-lockout-policy-and-open.jpg" alt="Opening the Account Lockout Policy"/>
</p>
<br />

5. Right clicking Account Lockout Threshold and opening its properties.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__5.-r-click-account-lockout-threshold-and-click-properties-to-get-to-this-menu.jpg" alt="Opening Account Lockout Threshold properties"/>
</p>
<br />

6. Setting the threshold to three failed attempts. This is the setting that matters most — too high and brute force attempts go unchecked, too low and users lock themselves out constantly. Three is aggressive for a production environment but makes the behaviour easy to demonstrate.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__6.-set-so-that-user-is-locked-out-after-3-failed-password-attempts.jpg" alt="Setting the lockout threshold to three attempts"/>
</p>
<br />

7. Applying the threshold triggers a prompt about the related settings.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__7.-after-clicking-apply-you-will-be-met-with-this---we-can-change-these-right-after.jpg" alt="Prompt about related lockout settings"/>
</p>
<br />

8. Windows auto-populates lockout duration and reset counter with suggested values, which can then be adjusted manually.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__8.-autoamtically-popualtes-with-these-policy-settings%2C-we-can-go-in-and-change-manually-.jpg" alt="Automatically populated lockout policy settings"/>
</p>
<br />

9. Adjusted to 20 minute durations, with the administrator account excluded from lockout. That exclusion is deliberate — locking out the only account that can unlock other accounts is a well-known way to lock yourself out of your own domain.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__9.-these-are-the-new-settings---20-min-durations-and-admin-can%27t-be-logged-out---r-click-and-properties-to-edit-each-one.jpg" alt="Final lockout policy settings"/>
</p>
<br />

10. Right clicking and enforcing the policy. Without enforcement it can be overridden by policies at other levels, and it will look configured while doing nothing.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__10.-r-click-and-make-sure-to-enforce-the-policy-for-it-to-work.jpg" alt="Enforcing the lockout policy"/>
</p>
<br />

11. Testing it — entering the wrong password three times for John Doe locks the account, exactly as configured.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__11.-entered-password-wrong-3-times-for-John-Doe---now-he-is-locked-out.jpg" alt="Account locked out after three failed attempts"/>
</p>
<br />

12. The lockout message the user sees.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__12.-Message-stating-that-John-Doe-is-locked-out-.jpg" alt="Lockout message shown to the user"/>
</p>
<br />

13. Back on the domain controller, right clicking the user and choosing Reset Password.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__13.-right-ckick-user-and-choose-reset-password.jpg" alt="Resetting the password from AD Users and Computers"/>
</p>
<br />

14. Setting a new password and ticking Unlock Account. Worth being conscious that whatever is set here is a password the administrator now knows — which is why the next step matters.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__14.-Set-new-password%2C-make-sure-unlock-is-checked-and-unlock---mention-how-this-password-is-given-to-a-user-%28they%27ll-know-it%29.jpg" alt="Setting a new password and unlocking the account"/>
</p>
<br />

15. Opening the user's properties and ticking the box requiring them to change their password at next logon. This is what closes the gap — the temporary password stops being valid the moment the user signs in.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__15.-right-click-John-doe%2C-properties%2C-then-check-the-box-to-get-the-user-to-change-their-password.jpg" alt="Requiring a password change at next logon"/>
</p>
<br />

16. Confirmation of the password change.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__16.-PAssword-change-dialogue-confirmation.jpg" alt="Password change confirmation dialogue"/>
</p>
<br />

17. The same job done from PowerShell, using the reset password cmdlet against the janedoe account. Repeat the password, enter, and it is changed — considerably faster than the GUI path once you are comfortable with it, and scriptable across multiple accounts if needed.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__9.-AD-PASSWORD-RESET__17.-reset-password-Cmdlet-from-within-Powershell-for-janedoe-user---repeat-password-and-enter---will-be-changed.jpg" alt="Resetting a password using PowerShell"/>
</p>
<br />

<h2>Outcome</h2>

An enforced account lockout policy triggering after three failed attempts, with the administrator account deliberately exempted. An account locked out under real conditions, then recovered two ways — through Active Directory Users and Computers with a forced password change at next logon, and through PowerShell. Between them these cover the majority of what a support desk actually gets asked to do with Active Directory.

<p>
LINK BACK TO THE MAIN PROJECT CONTENTS PAGE - https://github.com/wahidonchain/AD-Inside-Virtualbox
</p>
