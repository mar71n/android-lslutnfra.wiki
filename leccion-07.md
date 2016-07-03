# Lección 7

# Thread

[Threads - developer.android.com](http://developer.android.com/intl/es/guide/components/processes-and-threads.html#Threads)


### MainActivity.java
``` java
package com.example.mrampoldi.contadorclase7;

        import android.os.Handler;
        import android.os.Message;
        import android.support.v7.app.AppCompatActivity;
        import android.os.Bundle;
        import android.view.View;
        import android.widget.Button;
        import android.widget.TextView;

public class MainActivity extends AppCompatActivity 
                          implements Handler.Callback, View.OnClickListener {
    private TextView txt2;
    private Hilo h;
    private boolean parado = false;
    private Button pulsador;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        pulsador = (Button) findViewById(R.id.botonPulsador);

        txt2 =  (TextView) findViewById(R.id.txtView);

        Handler hh = new Handler(this);

        h = new Hilo(hh);
        h.start();

        pulsador.setOnClickListener(this);
    }

    @Override
    public boolean handleMessage(Message msg) {
        String s = (String) msg.obj;
        txt2.setText(s);
        return false;
    }

    @Override
    protected void onDestroy() {
        h.interrupt();
        super.onDestroy();
    }

    @Override
    public void onClick(View v) {
        if(parado){
            parado = false;
            pulsador.setText("PARAR");
            synchronized (h){
                h.notify();
            }
        }else{
            parado = true;
            pulsador.setText("ARRANCAR");
            synchronized (h){
                h.pausar();
            }
        }
    }
}
```

### Hilo.java
``` java
package com.example.mrampoldi.contadorclase7;

import android.os.Handler;
import android.os.Message;
import android.util.Log;

public class Hilo extends Thread {
    private Handler hh;
    private boolean flagPausa = false;
    public Hilo(Handler hh){
        this.hh = hh;
    }
    @Override
    public void run() {
        int i = 0;
        while (true){
            i++;
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                Log.d("thread", "salgo del thread");
                return;
            }
            if (flagPausa){
                flagPausa = false;
                try {
                    synchronized (this){
                        Log.d("1","Entro en PAUSA");
                        wait();
                    }
                } catch (InterruptedException e) {
                    Log.d("thread", "salgo del thread");
                    return;
                }
            }
            Log.d("thread", "contador : " + i);
            Message msg = new Message();
            msg.arg1 = i;
            msg.obj = "contador = " + i;
            hh.sendMessage(msg);
        }
    }
    public void pausar(){
        flagPausa = true;
    }
}
```

### activity_main.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.mrampoldi.contadorclase7.MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="contador : 0"
        android:id="@+id/txtView" />

    <Button
        style="?android:attr/buttonStyleSmall"
        android:layout_width="120dp"
        android:layout_height="wrap_content"
        android:text="PARAR"
        android:id="@+id/botonPulsador"
        android:layout_below="@+id/txtView"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true"
        android:layout_marginTop="59dp" />
</RelativeLayout>
```