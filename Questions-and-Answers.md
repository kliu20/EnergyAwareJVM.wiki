<h2> Instrumentation and Optimization Workflow </h2>

Quick Definitions:
<ul>
    <li>HIR: Higher Intermediate Representation</li>
    <li>LIR: Lower Intermediate Representation</li>
</ul>

<h3>Optimization/Instrumentation Workflow</h3>

Compiled code into a sequence of transformations as below 
<ul>
<li> Byte-codes is transformed into HIR </li>
<li> HIR Optimizations using SSA form </li>
<li> Transforming HIR into LIR</li>
<li> Instrumentation is added during the transformation process from HIR into LIR</li>
<li> Transforming LIR to MIR </li>
<li> Optimizing MIR code</li>
<li></li>
</ul>


