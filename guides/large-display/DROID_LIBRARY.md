# Using the Droid Library and Sequence Banks

**Document revision 4 — Reviewed November 22, 2026**

## What the Droid Library stores

The Droid Library organizes multiple droids and multiple Full Droid Sequence
banks on the Large Display SD card.

Each saved Droid is isolated by its Master MAC and can have its own:

- Full Droid Sequence projects and banks;
- Quick Actions;
- applicable RC mappings and RC actuators;
- device setup templates and backups; and
- saved catalog data.

## What happens the first time

The Droid Library requires a usable SD card. Without one, the screen shows
**SD Card Required** and blocks every naming and bank action. Insert the
prepared DroidLink SD card and tap **Recheck SD**. The Master can remain
connected while the card is inserted.

After the Display is paired with a Master, it automatically prepares that
Droid's MAC-address folder and Main Bank on the SD card. This is normal even if
the **Saved Droids** list is empty.

- **Saved Droids** contains friendly names used to return to different Masters.
- **Sequence Banks** contains the Full Droid Sequence sets for the current
  Master.
- Main Bank works before the current Droid has a friendly name.
- Naming the current Droid keeps its existing folder, banks, and sequences. It
  does not deploy anything.

## Name the current Droid

1. Pair and connect the Large Display to the intended Master.
2. Open **Tools**, then **Droid Library**.
3. Tap **Name Current**.
4. Enter a friendly name and tap Save.

The Droid now appears under **Saved Droids**. Its SD folder retains the unique
Master MAC even when a friendly name is used. Saving another Droid with the
same friendly name cannot merge the two Masters.

## Switch droids

1. Confirm there are no unsaved sequence drafts or active maintenance tasks.
2. Tap the saved Droid.
3. Review the confirmation and tap **Switch Droid**.
4. Wait for the Display to reconnect and reload the selected Droid's storage
   context.
5. Run Update Droid if its catalog is not current.

Switching changes the configured Master and the SD data context. It does not
reprogram devices belonging to either Droid.

## Main Bank and named banks

Every Droid has a Main Bank and can have named banks. Each bank contains up to
31 user Full Droid Sequence projects:

- `DSEQ01` through `DSEQ31` belong to the bank.
- `DSEQ00` Home All is protected and shared rather than copied as a normal
  user slot.

The summary uses two separate lines:

- **Editing** is the SD bank where projects are being viewed and saved.
- **On Droid** is the bank whose 31 user slots were verified on the Droid.

**On Droid: Unknown - Activate a Bank** does not mean the SD files were lost.
It means the Display cannot prove which bank is currently installed. Do not
activate a bank merely to clear this status. Activation replaces every live
`DSEQ01`-`DSEQ31` slot with the contents of the selected SD bank.

## Create an empty bank

Tap **+ New**, enter a name, and save. The new bank starts with empty user
sequence slots and default/empty bank controls. It is created on SD only and
does not change the live Droid.

## Copy a bank

Select the source bank, tap **Copy**, enter the new name, and wait for the copy
to finish.

A bank copy includes its user projects, labels, Quick Actions, and saved RC
controls. Creating the copy does not automatically activate it.

## Activate a bank

Activation is a replacement operation, not an import from the live Droid. It
does not copy existing Master or device sequences into the selected SD bank.
Before activating a bank on an existing droid, confirm that the bank contains
every user Full Droid Sequence that should remain installed.

1. Tap the desired bank.
2. Review the activation warning.
3. Confirm activation.
4. Keep the Master, Display, and required devices powered.
5. Wait until the bank reports **Editing + Live** or **On Droid**, and confirm
   the summary shows the intended bank under **On Droid**.

Before replacing the live bank, the Display snapshots the live bank's current
RC controls. It then validates required devices, locks normal operation,
replaces the live user sequence slots and applicable RC controls, verifies the
result, and releases the lock.

A device used by the new bank must be online. An unrelated saved device does
not block activation.

## Delete an SD bank

Use the trash control beside a non-protected bank and confirm deletion. This
removes only that SD bank. It does not remove already-deployed sequences from
the Master or devices.

## Clear Droid Seqs

**Clear Droid Seqs** removes `DSEQ01` through `DSEQ31` sequences and their live
RC references from the Master and participating devices.

It keeps:

- `DSEQ00` Home All;
- every SD bank and saved project; and
- the named Droid profile.

The Display saves the live bank's controls before clearing. Wait for the full
lock, clear, and unlock operation to complete.

## Banks, Quick Actions, and RC controls

Quick Actions and applicable RC settings follow the live bank. This is why the
same physical RC button or Dashboard Quick Action can intentionally do
different things in different banks.

After editing a mapping or actuator, save it to the Master. The next bank
snapshot preserves that live configuration with the bank.

## Recommended bank test

1. Name the current Droid.
2. Create a bank named `TEST BANK`.
3. Add and deploy one harmless light sequence in `DSEQ01`.
4. Assign a distinct Quick Action label in the test bank.
5. Activate Main Bank and note its controls.
6. Activate Test Bank and wait for **Editing + Live**.
7. Confirm `DSEQ01` and the Quick Action changed.
8. Switch back to Main Bank and confirm the original controls return.

## Troubleshooting

### A bank is being edited but is not on the Droid

**Editing** chooses the SD context. Activation must finish before the Droid uses
the bank. Read the status and correct any required offline device.

### Activation stops on a device

Power the named required device, confirm it is updated and compatible, then
activate again. Unused devices should not block the replacement bank.

### A Quick Action or RC mapping changed

Bank controls follow the bank on the Droid. Confirm the **On Droid** bank shown
in the summary.

### A deleted bank still runs on the Droid

Deleting an SD bank does not remove its already-deployed live copy. Activate a
different bank or use **Clear Droid Seqs**.

### A switched Droid shows old catalog information

Run Update Droid and Update Audio after connecting to that Master.

### A bank operation is interrupted

Do not operate the Droid until the Display and Master reconnect and report a
clear final state. If the maintenance lock cannot be released, reboot the
Master before operating and activate the intended bank again.
