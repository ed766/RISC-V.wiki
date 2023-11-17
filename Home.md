Welcome to the RISC-V wiki!

Changelog

## 11/17/23
<p>-Created module that is able to do a Dadda tree, required a signifcant amount of effort. <br>
-Working on documentation on how I did this in great detail once done since I could find little good information about Dadda Multiplier's implementation in System Verilog, only others on Github were done statically
<p>-Was not able to make enough progress yet to get multiplication set up but tree itself is set up. Goes without saying that it is untested. <br>
-Created half and full adder modules to use for the reduction steps of the Dadda Multiplier.
<p>-Created additional tests for Adder, Subtractor to do a sequence of randomized tests and check with golden model. This then calculates the total number of tests correct out of the total done, meaning that the user does not have to check each test manually<br>
<p> ## 11/16/23 <br>
-Implemented working CLA and Subtraction module. Took a good amount of checking, many changes made including those to assign statements, movement of instantiations for CLA, Subtraction from ALU_TB to ALU.sv in order to improve TB readibility. 
<p> ## 11/15/23 <br>
-Initial Module, contains a tested ALU and control setup that allows for the correct basic arthimetic operation(addition,subtraction,multiplication,division,set less than) based on the inputted opcode, funct 3, funct 7.
-Untested module for Carry Look Ahead Adder(CLA) and Subtraction module