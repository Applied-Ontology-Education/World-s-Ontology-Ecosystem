# Part 3: Ask an AI to Model the Same Scenario

Three disagreements between my pattern and Claude's:







# Day 5 Capstone

## Participants
Claire Allen

## Model

DesignPattern_ClaireAllen.ttl

## Three Definitions

1. has_maintenance_request_type def: In a work order, the stated recommendation based on the information found in a particular report
2.Act of Inspection def: A process, usually done by someone in a technician role, which measures the vibration rate of a pump
3. Report def: A GDC that documents the results of the Act of Inspection

## AI Comparison

### Difference 1

**AI suggestion:**  
 Claude made Technician a subclass of person. While this may be tempting for beginners, BFO users know that Technician is a role that is temporary and context specific. In Claude's defense, I didn't tell it to be BFO conformant.
**Decision:**  REJECT   

### Difference 2

**AI suggestion:**  
Claude included a unit of measure class with the instance 'millimetre per second' which, while pretentious, is a level of fidelity that this model will likely need if it acquires additional inspection results. ACCEPT. It would need some edits to connect it BFO-wise, but establishing consistent measurment units is beneficial to broader data sets. 
**Decision:** ACCEPT  
 
### Difference 3

**AI suggestion:**  
Claude created a Schedule interval class with an instance of 30 days.  While this was stated in the prompt, it wasn't emphasized as important and I neglected to include it since it had no bearing on the other entities. However, in order for this to be useful, we would also need to establish dates for the inspection instances so that we could ensure the interval is being properly met. 
**Decision:** MODIFY  

## Reasoner Results

- Consistent

## Operational View

| Application field | Ontology source |
|---|---|
| Pump | class material entity/"Pump" |
| Last inspection | class process/"Act of Inspection" | <-- Although this is ambiguous whether it wants the instance of inspection or the date of inspection
| Measured vibration | data property in the report "has_vibration_measurement" |
| Maintenance action | data property in the work order "has_maintenance_request_type" |
| Work order | class GDC/"Work Order" |

**Lossy:** YES 
The table does not include the technician, nor does it indicate whether anything about the 30-day interval that is required. It does not indicate if or when any maintenance action has or will take place. It becomes a pile of data about the vibration on any given inspection with no additional context.

**Divergent:** NO 
Because the model is still small, it does not yet seem divergent.  However, with any expantion, it could become divergent because of the lossy data. Without additional context, there is little knowledge that can be derived.  Even knowing if Alex vs another technician consistently requests replacement vs. repair could be important information in this model long-term.

## Most Important Lesson from the Week

Generating ontologies is both an art and a science. There is a level of detail appropriate to each problem that may be very different in another context. AI is not bad at creating ontologies, even BFO-conformant ones when specifically instructed to do so. However, AI, like an individual, should not be blindly trusted. Consider the problem and what needs to be solved. Do no more and no less.