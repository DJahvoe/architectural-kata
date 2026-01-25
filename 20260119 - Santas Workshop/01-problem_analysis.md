# Problem Analysis

## Workflow/Background Analysis

```
Santa gets millions of letters asking for presents each year. He needs help sorting through it all to make sure he fulfils each child’s wishes!
```

- NVN
	- Santa reads Letters (millions)
	- Child writes Letters 
- Child's Wishes -> Millions of letters -> Presents
- Important Keywords:
    - Millions

```
Many children have terrible handwriting, so the solution will need to be able to decipher the mail, as well as process emails, and voice phone calls, to generate toy orders for his elves to produce. These toy orders need to be consolidated into reports, as the elves need to know how many of each kind of toy needs to be produced.
```

- NVN
	- Processor decipher Mail, and then saves Mail
	- Processor saves Email
	- Processor saves PhoneCall
	- Mail, Email, PhoneCall converts to ToyOrder
	- Report consolidates ToyOrder
	- Elf reads Report
	- Elf produces Toy
- Adj
	- Letters needs to be Dechiper

- Method for Receiving Messages
    - Mail -> Terrible Handwriting
    - Emails
    - Voice Phone Calls
- Elves read Reports (kind of toy) -> Elves produce Toys
- Important Keywords:
    - Mail, Emails, Voice Phone Calls
    - Reports
    - Elves
    - Toys

```
The toy orders then have to be put together and stocked into Santa’s magic storeroom sack, with its specific location recorded along with child’s details.
```
- NVN
	- ToyOrder stores into Sack
	- ToyOrder sends to Child


- Important Keywords:
    - Toy -> Storeroom Sack
    - Sack
        - Location and Child Details


# Conclusion
- NVN
	- Santa reads Letters (millions)
	- Child writes Letters 
	- Processor decipher Mail, and then saves Mail
	- Processor saves Email
	- Processor saves PhoneCall
	- Mail, Email, PhoneCall converts to ToyOrder
	- Report consolidates ToyOrder
	- Elf reads Report
	- Elf produces Toy
	- ToyOrder stores into Sack
	- ToyOrder sends to Child