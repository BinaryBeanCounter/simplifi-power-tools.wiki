# Understanding simplifi split node DOM Structure
_as of 1 9 2024_

structure of a simplifi split node and associated PowerTool Calc node is as follows and fields are mapped as follows

```

    <div id="details-amount" sharedcomponentid="QAmountField"> => this.simplifiSplitNode 
     <div> => this.simplifiInputContainerNode (first child under QAmountField) we will use this to hide and show the field (this is cloned and added as a child to the this.simplifiSplitNode  to become this.powerToolCalcContainerNode node to ensure styles are consistent)
       <label>Amount</label>
       <div> => this.simplifiInputDiv
         <span>$</span> // removed in clone
         <input>(+/-)x.yz</input> => this.simplifiInputNode
       </div>
       <div>
         <>
       </div>
     </div>
     <div> => this.powerToolCalcContainerNode (now second child under QAmountField) we will use this to hide and show the field (this was cloned from this.simplifiInputContainerNode and added as a child to the this.simplifiSplitNode  to become this.powerToolCalcContainerNode node to ensure styles are consistent)
       <label>PowerTools Calc</label> => this.powerToolCalcInputLabel
       <div>
         <textarea>(+/-)x.yz</textarea> => this.powerToolCalcInputNode (replaced the input to support multiline)
       </div>
     </div> 
    </div>

```