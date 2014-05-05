# Dialplan's variables

## Variables

Variable ```${EXTEN}```:

- ${EXTEN} match with dialed extensions
- 9${EXTEN} will add number 9 to ${EXTEN}
- ${EXTEN:1} will remove first digit of ${EXTEN}
- ${EXTEN:2} will remove first 2 digits of ${EXTEN}
- ${EXTEN:1:3} will remove first digit and get 3 digits after

## Examples

If ${EXTEN} is 5501:

Manipulation | Results
------------ | -------
9${EXTEN}    | 95501
${EXTEN:1}   | 501
${EXTEN:2}   | 01
9${EXTEN:3}  | 91
${EXTEN:1:2} | 50

More example:

If caller dialed **901612345678** 
then a dialplan manipulation for ${EXTEN:1} will results **01612345678**  
and for ${EXTEN:0:3} will result **016**  
