# Day01 - Orange Pi Bring-up

## Objective

Setup Orange Pi Zero as remote firmware server.

## Result

SSH login successful.

ST-Link detected successfully.

STM32G0B1RE detected.

---

## Issue #1

### Symptom

lsusb could not detect ST-Link.

### Root Cause

USB cable only provided power.

### Solution

Replace with data-capable USB cable.

---

## Issue #2

### Symptom

st-info --probe

access error

### Root Cause

Linux USB permission issue.

### Solution

sudo st-info --probe