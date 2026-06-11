# User Story: Secure Area Welcome Message

## Story ID

US-SMOKE-01

## Title

As an authenticated user, I want to view the Secure Area welcome message.

## Application Under Test

**App name**: smoke
**App URL**: https://the-internet.herokuapp.com/secure

## Description

Verify that an authenticated user can access the Secure Area page and view the welcome message.

## Acceptance Criteria

### AC1: Welcome message is displayed

**Given** I am an authenticated user
**When** I open the Secure Area page
**Then** I should see the message:

"Welcome to the Secure Area. When you are done click logout below."
