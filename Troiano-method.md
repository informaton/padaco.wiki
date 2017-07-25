# Reference

## SAS code (1)

### create.pam_perday.sas
 

> Macro \%nw defines the duration of non-wear periods as well as wear periods within a day based on user       
> defined minimum length of non-wear period.                                                                
>                                                                                                           
> A non-wear period starts at a minute with the intensity count of zero. Minutes with intensity count=0 or  
> up to 2 consecutive minutes with intensity counts between 1 and 100 are considered to be valid non-wear   
> minutes. A non-wear period is established when the specified length of consecutive non-wear minutes is    
> reached. The non-wear period stops when any of the following conditions is met:                           
>   - one minute with intensity count \>100                                                                  
>   - one minute with a missing intensity count                                                             
>   - 3 consecutive minutes with intensity counts between 1 and 100                                         
>   - the last minute of the day                                                                            
>                                                                              
> Macro call \%nw(nwperiod=);                                                                                
> nwperiod: minimum length for the non-wear period, must be \>1 minute.                                      


References:
1. [SAS Programs for Analyzing NHANES 2003-2004 Accelerometer Data](https://epi.grants.cancer.gov/nhanes_pam/)
2. Choi, https://www.ncbi.nlm.nih.gov/pubmed/20581716