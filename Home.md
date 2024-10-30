This wiki describes the organisation of the product catalogue and how to contribute to it.

Links:
- (Handbook) Public interface to the catalogue of Swarm products:  
  https://swarmhandbook.earth.esa.int/catalogue/index
- (Content) The catalogue content itself is stored here:  
  https://github.com/Swarm-DISC/product-catalogue
- Software for editing etc:  
  https://github.com/Swarm-DISC/product-catalogue-tools
- Editor tool:  
  https://dev.swarmdisc.org/product-catalogue-tools/  
  (use this to edit a `json` record to be submitted the catalogue repo)

## Contributing

- Check the task list:  
  https://docs.google.com/spreadsheets/d/1SL-wyflHOKJb4L-BVI5vl-2dAPPyz_nbid02iEIzBAY/edit?usp=sharing  
  (this gives an overview of status of the catalogue records)
- Use the [editor](https://dev.swarmdisc.org/product-catalogue-tools/) to create a new record or alter an existing one; save the `json` file locally
- Submit a PR on this repo to make changes to the records, or [upload (to Ashley) here](https://cloud.mag.earth/s/K52yEk8cyraFQZQ)

### Hints

- HTML previews of each record can be viewed at:  
  https://swarm-disc.github.io/product-catalogue-tools/
- General HTML editing:  
  https://onlinehtmleditor.dev/
- Editing HTML Tables:  
  https://www.tablesgenerator.com/html_tables  
    - try "File / Paste table data" to input data from different sources, and if you are lucky it can translate the table. Click "Generate" below the table to get the HTML.
    - it's probably good also to remove formatting with "Table / Clear formatting"
    - it won't work with nested tables unfortunately (I worked around that by creating those as separate tables, e.g. where there are descriptions of flag meanings"
    - you can then paste the HTML into https://onlinehtmleditor.dev/ (after switching to "Edit HTML source code) to add other text, create a list of tables etc

### Process to update with Earth Online

1. Add a git tag to the repo (e.g. v4) to be sure what is being sent to the web team.
1. Raise a TellUS ticket to get it updated. There is a special option for this, go to:  
  TellUS / Service Catalog / Web Services, Social and News / EO Web Content Management / EO Web Service Request  
  https://esatellus.service-now.com/csp?id=esa_catalog_item&sys_id=c01c29dbdbdf334025057b47f496190a  
  and choose the Website option: SWARM Data Product Handbook 

### Old notes to be moved

- https://hackmd.io/@swarm/ry7MSGtF9
- https://docs.google.com/presentation/d/16OopAIOveH1ohuiwp3-7_SzgACit_Fs2w_x057tqwJo/edit?usp=sharing
- old upload folder:  
  https://drive.google.com/drive/folders/1itPjoR2bqdlUqUcQA9LWCgv0NwgNu2Dc?usp=share_link