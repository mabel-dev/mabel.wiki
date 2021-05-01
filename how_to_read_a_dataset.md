# How to: Read a Dataset

## What is a Dataset?

A Dataset is a set of records, these fall into three broad categories:

- **Static Data** Data that doesn't change and is always the same - this is
  generally reference data, like coversion rates between units. 
- **Batch Data** Data that you're able to get a complete copy of, but the copy
  may only be true for a period of time, like an employee list; you can get a
  complete list of employees but there's joiners and leavers so the list may
  change daily.
- **Stream Data** Data that doesn't end, it's just a constant feed of new
  information, like readings from a thermometer; you just append any new
  readings to the existing set of readings.



## How Do I Filter?

There are two main ways to filter data on read; filtering by date and filtering
by attributes.

### Filtering By Date

All reads are filtered by date

### Filtering By Attribute

