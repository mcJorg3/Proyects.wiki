
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;

public class MainActivity extends AppCompatActivity implements View.OnClickListener{

    Button bt_b1,bt_b2,bt_b3,bt_b4,bt_b5,bt_b6,bt_b7,bt_b8,bt_b9,bt_reset;
    EditText et_ganador;
    int turno,contador;
    char letra;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        super.setContentView(R.layout.activity_main);
        bt_b1=(Button)(super.findViewById(R.id.bt_b1));
        bt_b2=(Button)(super.findViewById(R.id.bt_b2));
        bt_b3=(Button)(super.findViewById(R.id.bt_b3));
        bt_b4=(Button)(super.findViewById(R.id.bt_b4));
        bt_b5=(Button)(super.findViewById(R.id.bt_b5));
        bt_b6=(Button)(super.findViewById(R.id.bt_b6));
        bt_b7=(Button)(super.findViewById(R.id.bt_b7));
        bt_b8=(Button)(super.findViewById(R.id.bt_b8));
        bt_b9=(Button)(super.findViewById(R.id.bt_b9));
        et_ganador=(EditText)(super.findViewById(R.id.et_ganador));
        bt_b1.setOnClickListener(this);
        bt_b2.setOnClickListener(this);
        bt_b3.setOnClickListener(this);
        bt_b4.setOnClickListener(this);
        bt_b5.setOnClickListener(this);
        bt_b6.setOnClickListener(this);
        bt_b7.setOnClickListener(this);
        bt_b8.setOnClickListener(this);
        bt_b9.setOnClickListener(this);
        bt_reset=(Button)(super.findViewById(R.id.bt_reset));
        bt_reset.setOnClickListener(this);
    }

    @Override
    public void onClick(View v) {

        contador++;
        turno=contador%2;//verificamos i es par o impar solo devuelve  0 o 1
        //con el residuo comparamos con el if
        if(turno==1){//jugador 1
            imprimirXO('X',v);
        }else{//juagor 2
            imprimirXO('O',v);
        }

    }

    public void imprimirXO(char letra,View v){

        if(v.getId()==R.id.bt_b1){
            bt_b1.setText(letra+"");
            bt_b1.setEnabled(false);
        }
        else if(v.getId()==R.id.bt_b2){
            bt_b2.setText(letra+"");
            bt_b2.setEnabled(false);
        }
        else if(v.getId()==R.id.bt_b3){
            bt_b3.setText(letra+"");
            bt_b3.setEnabled(false);
        }
        else if(v.getId()==R.id.bt_b4){
            bt_b4.setText(letra+"");
            bt_b4.setEnabled(false);
        }
        else if(v.getId()==R.id.bt_b5){
            bt_b5.setText(letra+"");
            bt_b5.setEnabled(false);
        }
        else if(v.getId()==R.id.bt_b6){
            bt_b6.setText(letra+"");
            bt_b6.setEnabled(false);
        }
        else if(v.getId()==R.id.bt_b7){
            bt_b7.setText(letra+"");
            bt_b7.setEnabled(false);
        }
        else if(v.getId()==R.id.bt_b8){
            bt_b8.setText(letra+"");
            bt_b8.setEnabled(false);
        }else{
            bt_b9.setText(letra+"");
            bt_b9.setEnabled(false);
        }

        ganador(letra);
        if(v.getId()==R.id.bt_reset){
            limpiar(bt_reset);
        }
    }
    public void ganador(char letra){
        if(bt_b1.getText().toString().equals(letra+"") && bt_b2.getText().toString().equals(letra+"") && bt_b3.getText().toString().equals(letra+"") ) {
            et_ganador.setText("el ganador es " + letra);
          /*
            bt_b1.setEnabled(false);
            bt_b2.setEnabled(false);
            bt_b3.setEnabled(false);
            bt_b4.setEnabled(false);
            bt_b5.setEnabled(false);
            bt_b6.setEnabled(false);
            bt_b7.setEnabled(false);
            bt_b8.setEnabled(false);
            bt_b9.setEnabled(false);
        */
        }
        else if(bt_b4.getText().toString().equals(letra+"") && bt_b5.getText().toString().equals(letra+"") && bt_b6.getText().toString().equals(letra+"") ){
            et_ganador.setText("el ganador es "+letra);


        }
        else if(bt_b7.getText().toString().equals(letra+"") && bt_b8.getText().toString().equals(letra+"") && bt_b9.getText().toString().equals(letra+"") ){
            et_ganador.setText("el ganador es "+letra);


        }
        else if(bt_b1.getText().toString().equals(letra+"") && bt_b4.getText().toString().equals(letra+"") && bt_b7.getText().toString().equals(letra+"") ){
            et_ganador.setText("el ganador es "+letra);


        }
        else if(bt_b2.getText().toString().equals(letra+"") && bt_b5.getText().toString().equals(letra+"") && bt_b8.getText().toString().equals(letra+"") ){
            et_ganador.setText("el ganador es "+letra);


        }
        else if(bt_b3.getText().toString().equals(letra+"") && bt_b6.getText().toString().equals(letra+"") && bt_b9.getText().toString().equals(letra+"") ){
            et_ganador.setText("el ganador es "+letra);


        }
        else if(bt_b1.getText().toString().equals(letra+"") && bt_b5.getText().toString().equals(letra+"") && bt_b9.getText().toString().equals(letra+"") ){
            et_ganador.setText("el ganador es "+letra);


        }
        else if(bt_b3.getText().toString().equals(letra+"") && bt_b5.getText().toString().equals(letra+"") && bt_b7.getText().toString().equals(letra+"") ){
            et_ganador.setText("el ganador es "+letra);


        }else{
            if(contador==9){
                et_ganador.setText("empate");
            }
        }
        limpiar(bt_reset);

    }
    public void limpiar(Button bt){
        bt_b1.setText("");
        bt_b2.setText("");
        bt_b3.setText("");
        bt_b4.setText("");
        bt_b5.setText("");
        bt_b6.setText("");
        bt_b7.setText("");
        bt_b8.setText("");
        bt_b9.setText("");
    }
}
