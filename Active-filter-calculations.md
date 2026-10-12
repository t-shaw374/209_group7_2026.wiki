<html><body>
<!--StartFragment--><h1 dir="ltr">SIGNAL CONDITIONING INVESTIGATIONS: DIFFERENCE AMPLIFIER BODE ANALYSIS</h1>

<h2 dir="ltr">Overview</h2>

<p dir="ltr"><strong>Purpose:</strong> Subtract the two input signals (Vvs and Vis), apply gain, and low-pass filter the result before measurement. Find the frequency response (Bode plot) and choose component values.</p>

<ul dir="ltr">
<li><strong>Input:</strong> 500 Hz source signals, Vis (inverting) and Vvs (non-inverting)</li>
<li><strong>Output:</strong> filtered difference signal, offset by the 2.1 V reference</li>
<li><strong>Supply:</strong> 5 V and GND (U5B)</li>
</ul>

<h2 dir="ltr">Circuit</h2>

<div dir="ltr">
Item | Description
-- | --
U5B | Op-amp, 5 V supply
Vis | Signal input, through R20 to the inverting input
Vvs | Signal input, through R22 to the non-inverting input
R19 \|\| C14 | Feedback from output to inverting input
R23, C16 | Divider and filter at the non-inverting input
Vref | 2.1 V reference at the bottom of R23
D7, D9 | Input clamp diodes

</div>

<p dir="ltr"><strong>Assumptions</strong></p><!--EndFragment-->
</body>
</html>