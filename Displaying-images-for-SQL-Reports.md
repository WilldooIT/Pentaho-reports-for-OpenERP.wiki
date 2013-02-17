When creating SQL reports that need to pull images from OpenERP, simply selecting the column that holds the image will not be enough. OpenERP stores images base64 encoded, so we need to use the decode function in order to convert it to proper binary. The only problem is that OpenERP sometimes injects characters into the base64 encoded text, so they need to be filtered out. The following example SQL shows how to do this: 


`select decode(replace(encode(logo,'escape')::text,E'\012',''),'base64') as logo from res_company;`

This selects all the logos from all of the companies configured in an openerp database.