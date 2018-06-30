<h2> Instrumentation and Optimization Workflow </h2>

<h3>Quick Definitions:</h3>
<ul>
    <li>HIR: Higher Intermediate Representation</li>
    <li>LIR: Lower Intermediate Representation</li>
</ul>

<h3>Optimization/Instrumentation Workflow</h3>

Java byte-code goes through the following steps to produce a final machine-code

<ul>
<li> Byte-codes is transformed into HIR </li>
<li> HIR Optimizations using SSA form </li>
<li> Transforming HIR into LIR</li>
<li> Instrumentation is added during the transformation process from HIR into LIR</li>
<li> Transforming LIR to MIR </li>
<li> Optimizing MIR code</li>
</ul>

Part of JikesRVM source code that performs the transformation is the class 
<a href="https://github.com/JikesRVM/JikesRVM/blob/master/rvm/src/org/jikesrvm/compilers/opt/hir2lir/ExpandRuntimeServices.java">ExpandRuntimeServices.java</a>

<h3>Instrumenting Methods</h3>
Any method that is being recompiled by the optimizing compiler ... is represented by the <a href="https://github.com/JikesRVM/JikesRVM/blob/master/rvm/src/org/jikesrvm/compilers/opt/ir/IR.java">org.jikesrvm.compilers.opt.ir.IR </a>.

This class enables to iterate through all instructions of this method, and insert certain new instructions at specific locations. This is where Kenan's code inserts <b>startProfile</b> and <b>endProfile</b> methods. 

<h3>Code Except/Example</h3>

<code>
NormalMethod startProfileMtd = Entrypoints.startProfile;
                        NormalMethod endProfileMtd = Entrypoints.endProfile;

                        Instruction start;
                        StringConstantOperand clsName = new StringConstantOperand(
                                        cls.toString(), Offset.fromIntSignExtend(cls
                                                        .getDescriptor().getStringLiteralOffset()));



                        start = Call
                                        .create1(CALL, null,
                                                        IRTools.AC(startProfileMtd.getOffset()),
                                                        MethodOperand.STATIC(startProfileMtd), clsName,
                                                        new IntConstantOperand(method.methodID));

                        start.position = ir.firstInstructionInCodeOrder().position;
                        start.bcIndex = RUNTIME_SERVICES_BCI;
</code>

