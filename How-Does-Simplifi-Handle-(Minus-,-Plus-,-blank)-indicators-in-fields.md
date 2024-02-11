** Simplifi Assigns Directional indicators(+,-,blank) based on the impact(increase, decrease) and type of category impacting the Overall Transaction Type which is defined by (Net Amount Field(+,-,blank) and overall Category(Income, expense, transfer) of the transaction)

** Overall Category of a transaction is defined as Income if 1) At least one category is income 2)  Transaction is not part of any expense series 3)Transaction is not part of an linked transfer
<table>
<thead>
  <tr>
    <th colspan="3" rowspan="3"></th>
    <th colspan="6">Main Transaction Type<br>(Net Amount Field)<br>(Overall Category)**</th>
  </tr>
  <tr>
    <th colspan="2">Expense</th>
    <th colspan="2">Income</th>
    <th colspan="2">Transfer</th>
  </tr>
  <tr>
    <th>Increase</th>
    <th>Decrease</th>
    <th>Increase</th>
    <th>Decrease</th>
    <th>Increase</th>
    <th>Decrease</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="6">Row Type<br>(Split Rows)<br>(Row Category Type)</td>
    <td rowspan="2">Expense</td>
    <td>Increase</td>
    <td>Blank<br>(Contributes to Net Amount Field)</td>
    <td>Blank<br>(Takes away from Net Amount Field)</td>
    <td>Blank<br>(Takes away from Net Amount Field)</td>
    <td>Blank<br>(Contributes to Net Amount Field)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Decrease</td>
    <td>+<br>(takes away from the Net Amount Field)</td>
    <td>+<br>(Contributes to the Net Amount Field)</td>
    <td>+<br>(Contributes to the Net Amount Field)</td>
    <td>+<br>(Takes away from Net Amount Field)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">Income</td>
    <td>Increase</td>
    <td>N/A or BLANK <br>(Main Transaction Type becomes Income decrease and Net Amount Field flips to - , unless transaction is linked to a bill then BLANK)</td>
    <td>N/A or BLANK <br>(Main Transaction Type becomes Income decrease and Net Amount Field flips to - , unless transaction is linked to a bill then BLANK)</td>
    <td>Blank<br>(This contributes to Net Amount Field)</td>
    <td>Blank<br>(Takes away from Net Amount Field)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Decrease</td>
    <td>N/A or BLANK <br>(Main Transaction Type becomes Income decrease and Net Amount Field flips to - , unless transaction is linked to a bill then BLANK)</td>
    <td>N/A or BLANK <br>(Main Transaction Type becomes Income decrease and Net Amount Field flips to - , unless transaction is linked to a bill then BLANK)</td>
    <td>- <br>(takes away from Net Amount Field)</td>
    <td>-<br>(Contributes to Net Amount Field)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">Transfer</td>
    <td>Increase</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Decrease</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>

How I a Plan to Implement the Calc Direction indicators in the power tool calc

![DecisionProcessForSimplifiCalcDirection](https://github.com/BinaryBeanCounter/simplifi-power-tools/assets/155329716/e83fa7da-f77e-4e5a-9df2-cc0162401c8c)

