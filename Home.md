#ambiota

Agent based modeling of human gut microbiome interactions and perturbations

## _Description_ 

This is an agent-based model of interactions between two bacterial specices and between species and the gut. The model is based on kinetic reactions describing bacterial fermentation of polysaccharides to acetate and propinate and fermentation of acetate to butyrate. The model confirms a hypothesis of feedbacks mechanisms necessity for providing functionality and stability of the system after disturbance. High fraction of bacterial community was shown to mutate during antibiotic treatment, though sensitive strains could b
ecome dominating after recovery. The recovery of sensitive strains is explained by fitness cost of the resistance. The model demonstrates not only quantitative dynamics of bacterial species, but al
so gives an ability to observe the emergent spatial structure and its alteration, depending on various feedback mechanisms. Visual version of model shows that spatial structure is a key factor, which helps bacteria to survive and to adapt to changed environmental conditions. 

So, the model includes following feedbacks mechanisms between components of the system:

 1) Bacterial interactions:
 
 **FB1:** Bacteria of type 2 produce toxins which lead to bacteria type 2 death later on, bacteria of type 1 consume these
toxins therefore detoxifying media. Toxicity level of produced substrate and degree of cross-feeding dependency have a
strong impact on the system behavior.

 **FB2:** Bacteria of type 2 produces toxins inhibiting growth of type 1, thus controlling its abundance, i.e. if bacteria
of type 1 is dominant, type 2 produces toxins. These two bacterial types are segregated in the gut, because location
near toxin is not favorable for sensitive bacteria.

 2) Abundance of bacterial colony is regulated by toxins/nutrient production of the gut mucus as response to absorption
 of SCFAs (Propionate, Butyrate), bacterial abundance or total SCFA concentration in the gut:
 
**FB3:** Toxins are of the same type as in the toxin-antitoxin system. The amount of produced toxins corresponds to a
difference between abundances of two bacterial types. 

**FB4:**  Toxins are of the same type as in the toxin-antitoxin system. The amount of the produced toxins depends on
difference of SCFA concentrations. This type of feedback increases response time of the system to the bacterial
abundance variation compared to FB3. 

**FB5, FB6**: Gut produces toxins of a different type, which are harmful to one bacterial type. Amount of toxins
corresponds to number (concentration) of absorbed SCFA produced by this bacterial type: that is propionate for bacteria
of type 1, butyrate for bacteria of type 2. 

**FB7**: Gut produces polysaccharides degraded only by bacterial type 1, depending on butyrate concentration. There is no
point to examine production of polysaccharides for bacteria type 2, because they already have more nutrient sources.


## _How to use_

You can run the model from terminal with following command:
```
java -jar BacterConsol.jar -i <set.file> -o <output.file> [options]
```
**-i** ```<set.file>``` - input file with extendet program parameters

**-o** ```<output.file>``` - output file with numbers of components in the system at each time point

[options]:

 * **-mod**: type of FB between gut and bacteria:
   *    0- the base type (polysaccharides intaked from food and gut)
   *    1 - the gut produces polysacharides depending on butyrate concentration 
   *    2 - the gut produces toxins, which are harmful for one bacterial  type, depending on diffrence between abundances of two bacterial types (FB3)
   *    3 - the gut produces toxins, which are harmful for one bacterial  type, depending on diffrence of SCFA concentration(FB5,6)
   *    4 - the gut produces polysacharides degaradable only by bacteria type 1 depending on butyrate concentration(FB7)
 *  **-v, --visaul**: if you wont to run visual version
 *  **-h, --help**: help message

### set file
set file mast to have following parameters:

     k_Ac_1  - reaction rate constants to bacerial type 1 
               of the conversion of polysaccharides to acetate (mmol/hour)
     k_Ac_2 - reaction rate constants to bacerial type 2
              of the conversion of polysaccharides to acetate (mmol/hour)
     k_But_1 - reaction rate constants to bacerial type 1 
               of the  conversion of acetate to butyrate (mmol/hour)
     k_But_2 - reaction rate constants to bacerial type 2 
               of the  conversion of acetate to butyrate (mmol/hour)
     k_Prop_1  - reaction rate constants to bacerial type 1
                 of the conversion of polysaccharides to propionate (mmol/hour)
     k_Prop_2 - reaction rate constants to bacerial type 2
                of the conversion of polysaccharides to propionate (mmol/hour)
     k_toxin1_1 - reaction rate constants to bacerial type 1 
                  of the  conversion of substrateto toxin of type 1 (mmol/hour)
     k_toxin1_2 - reaction rate constants to bacerial type 2
                  of the  conversion of substrateto toxin of type 1 (mmol/hour)
     k_antitoxin1_1 - reaction rate constants to bacerial type 1 
                      of the toxin type 1 degradation (mmol/hour)
     k_antitoxin1_2 - reaction rate constants to bacerial type 1 
                      of the toxin type 1 degradation (mmol/hour)
     Sense1_1 - sensitivity of bacerial type 1  to toxin type 1 
     Sense1_2 - sensitivity of bacerial type 2 to toxin type 1 
     Sense2_1 - sensitivity of bacerial type 1  to toxin type 2 
     Sense2_2 - sensitivity to toxin type 2 
     SenseA_1 - sensitivity of bacerial type 1 to antibiotic
     SenseA_2 - sensitivity of bacerial type 2 to antibiotic 
     R - radius of “food” search (mkm)
     eat_range  - possible bacteria lifetime without nutrients (hours); random number from range  (n*EatPeriod), where n > 0
     Speed - bacterial speed (mkm/hours)
     Amount_PS - initial number of polysaccharides
     Bacteria_1_count - initial number of bacterial type 1
     Bacteria_2_count - initial number of bacterial type 2 
     tickslimit - number of programm steps
     eatPeriod - food intake time lapse (hours)
     AntibioticPeriod - frequency of gavage (antibiotics)
     k_ant_intake - antibiotic dose (mmol/hours)
     FitnessCost - retardation constant
     
### output file
 An output file looks like:

| Ticks   | AcetateCount | ButyrateCount | PropionateCount | Toxin1Count | Toxin2Count | AntibioticCount | PsGutCount | PSCount | Bacteria_1 | Res1 | Bacteria_2 | Res2 | ID |
|---------|--------------|---------------|-----------------|-------------|-------------|-----------------|--------------|----------|------------|------|------------|------|----|
|    1    |  300         |   100   |100| 0 | 0 | 0 | 0|600|400|0|400|0| file.out |
|2|298|295|297| 0|0|0|0|603|387|1|381|1| file.out|  

* **Ticks** - number of program step
* **\*Count** - number of corresponding "agents"
* **Bacteria_1/2** - number of bacteria of type 1/2
* **Res1/2** - number of resistant bacteria of type 1/2
* **ID** - name of output file
        
## Example
```
 java -jar InteractionsGutModel.jar -v -i test.ini -o test.output -mod 1
```    

