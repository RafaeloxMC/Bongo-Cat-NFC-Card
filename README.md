# Bongo Cat NFC Card

![Bongo Cat NFC Card](pictures/pcb.png)

This is a simple NFC card I made! When you tap it, it opens a website you can set! I used Bezier curves for the top of the card. Two holes make it look like a cat's eyes, and the curves look like the ears. The PCB is intended to be printed as white-on-black.

## BOM (Bill of Materials)

Check out the [BOM](bom.csv) for a list of components used in this project.

## Tech Stack

- KiCad 10.0.9

## Flashing the Card

To allow writes to the card, send the following NFC command to it:

`A2:03:E1:10:6D:00,A2:04:03:04:D8:00,A2:05:00:00:FE:00`

For this step, you can use an app like NFC Tools on any phone. After that, you can write a URL to the card using the same app.

## Gallery

![PCB Editor](pictures/pcb_editor.png)

A photo of the PCB routing.

![Schematic](pictures/schematic.png)

This is the schematic for the card.
