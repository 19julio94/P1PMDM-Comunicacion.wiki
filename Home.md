DESCRIPCION DEL PROCESO

* Creamos dos Activity con sus correspondientes Fragments.
* En los XML de los fragment creamos un boton y un textView.
* En el MainActivityFragment creamos un objeto Intent que mande un texto al textView del Fragment del Activity2
* En el metodo onActivityResult,este metodo sirve para que si el CODIGO enviado a la activity2 es devuleto por la misma se enviara el texto definido en el MainActivity2Fragment
* Definimos **String str=getActivity().getIntent().getStringExtra("llamarActivity1");** que nos sirve que si la Activity 1 se ha comunicado podamos llamarla y enviarle el texto que tenemos definido en el Intent en el fragment2

botonEnviar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent i2=new Intent();
                i2.putExtra("LlamarActivity2","Hola desde la activity 2");

                getActivity().setResult(RESULT_OK,i2);
                getActivity().finish();


            }
});

* Desde el Intent le enviamos un texto definido que es Hola desde la activity 2 y si el RESULT_OK es correcto y corresponde al CODIGO que definimos nos mandara el texto a un textview de la activity1 y finalizamos la activity para que se mande el texto






