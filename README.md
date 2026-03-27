# Pass-or-Fail
#PYTHON PROGRAM TO ACCESS THE ELEMENTS IN THE DICTIONARY OF LIST AND PRINT WHETHER A PARTICULAR STUDENT IS PASSED OR FAILED WITH THE OBTAINED MARKS.
"Starting with small steps"
Author :DHANYASHREE P


dict_list={'No':[1,2,3,4,5,6,7,8,9,10,11,12,13,14,15],'Names':['Dhanya','Abhi','Harshi','Rakshi','Harika','Manya','Sandhya','Vidya','Manogna','Preethi','Seetha','Nayana','Vishu','Avi','Cherry'],'Marks':[99,87,97,47,76,34,98,18,66,75,23,89,99,100,78,90,65]}
for i in range(0,15):
   print((dict_list['No'][i]),":",(dict_list['Names'][i])," -",(dict_list['Marks'][i]))
   if (dict_list['Marks'][i])<50:
       print((dict_list['Names'][i])," is  FAILID!") 
   else:
       print((dict_list['Names'][i])," is  PASSED") 
    
