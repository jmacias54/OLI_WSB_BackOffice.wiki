magazine


[get_list_magazine]

Request : 

POST: http://dev-unotv.tmx-internacional.net/OLI_WSB_BackOffice/rest/magazine/get_list_magazine


Response : 

```json
[
    {
        "fcIdMagazine": "magazine-deportes",
        "fcDescripcion": "Magazine Deportes",
        "fcUrlExterna": "",
        "fiEstatus": 1,
        "fiOrden": null
    },
    {
        "fcIdMagazine": "magazine-home",
        "fcDescripcion": "Magazine Home",
        "fcUrlExterna": "",
        "fiEstatus": 1,
        "fiOrden": null
    },
    {
        "fcIdMagazine": "magazine-nacional",
        "fcDescripcion": "Magazine Nacional",
        "fcUrlExterna": "",
        "fiEstatus": 1,
        "fiOrden": null
    }
]
```


[get_magazine]

Request : http://dev-unotv.tmx-internacional.net/OLI_WSB_BackOffice/rest/magazine/get_magazine/{idMagazine}

POST: http://dev-unotv.tmx-internacional.net/OLI_WSB_BackOffice/rest/magazine/get_magazine/magazine-home


Response : 

```json
[
    {
        "fc_id_contenido": "001348e4-42b9-4caf-9eca-cd78ab0ef880",
        "fc_id_categoria": "ATL",
        "fc_tipo_nota": "geleria",
        "fc_id_class_video": "",
        "fc_titulo": "Test Nota 05",
        "fc_descripcion": "Descripción Test Nota 05",
        "fc_friendy_url": "test-nota-05",
        "fc_imagen": "10540125-Principal.jpg",
        "fc_fecha_publicacion": "2017-11-22 17:47:16.0",
        "fc_descripcion_categoria": "Atletas",
        "fc_id_magazine": "magazine-home",
        "fc_url_externa": "/",
        "fi_orden": null
    },
    {
        "fc_id_contenido": "001348e4-42b9-4caf-9eca-cd78ab0ef881",
        "fc_id_categoria": "ATL",
        "fc_tipo_nota": "geleria",
        "fc_id_class_video": "",
        "fc_titulo": "Test Nota 01",
        "fc_descripcion": "Descripción Test Nota 01",
        "fc_friendy_url": "test-nota-01",
        "fc_imagen": "10540125-Principal.jpg",
        "fc_fecha_publicacion": "2017-11-23 16:16:21.0",
        "fc_descripcion_categoria": "Atletas",
        "fc_id_magazine": "magazine-home",
        "fc_url_externa": "/",
        "fi_orden": null
    },
    {
        "fc_id_contenido": "001348e4-42b9-4caf-9eca-cd78ab0ef882",
        "fc_id_categoria": "ATL",
        "fc_tipo_nota": "geleria",
        "fc_id_class_video": "",
        "fc_titulo": "Test Nota 02",
        "fc_descripcion": "Descripción Test Nota 02",
        "fc_friendy_url": "test-nota-02",
        "fc_imagen": "10540125-Principal.jpg",
        "fc_fecha_publicacion": "2017-11-23 16:16:35.0",
        "fc_descripcion_categoria": "Atletas",
        "fc_id_magazine": "magazine-home",
        "fc_url_externa": "/",
        "fi_orden": null
    }
]
```


[save_magazine]



POST: http://dev-unotv.tmx-internacional.net/OLI_WSB_BackOffice/rest/magazine/save_magazine

Request : 

```json
{
    "id_magazine": "magazine-home",
    "lista": [
        {
            "fcIdMagazine": "magazine-deportes",
            "fcIdContenido": "001348e4-42b9-4caf-9eca-cd78ab0ef882",
            "fcUrlExterna": "/",
            "fiOrden": null
        },
        {
            "fcIdMagazine": "magazine-home",
            "fcIdContenido": "001348e4-42b9-4caf-9eca-cd78ab0ef881",
            "fcUrlExterna": "/",
            "fiOrden": null
        },
        {
            "fcIdMagazine": "magazine-deportes",
            "fcIdContenido": "001348e4-42b9-4caf-9eca-cd78ab0ef880",
            "fcUrlExterna": "/",
            "fiOrden": null
        }
    ]
}

```

Response : 

```json

1 ó 0
```