# Amir BIM Toolkit

A launcher for in-house BIM tools. It installs Revit add-ins and standalone
applications, and keeps them up to date.

## Install

Download the latest `amir-bim-toolkit-<version>-x64-setup.exe` from
[Releases](../../releases/latest) and run it.

It installs into your own user profile — **no administrator rights, no UAC
prompt**. Windows SmartScreen may warn that the publisher is unrecognised
because the installer is not code-signed: choose **More info → Run anyway**.

## Signing in

You need an account. It is created for you — there is no self sign-up — and
you get a message with a link to choose your password. If the link has expired,
type your email on the sign-in screen and press **Forgot password?**.

Once signed in you see every application in the catalog, and an **Update**
badge whenever a newer version is published.

Revit add-ins require Revit to be restarted after installing or updating.

## What is in this repository

Only release artifacts: the installer, its signature, and the update feed the
launcher reads. No source code.
