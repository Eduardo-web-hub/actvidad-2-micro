//actvidad-2-micro



char buffer[20];
int index = 0;

void setup() {

  Serial.begin(9600);   // Inicializa puerto serial a 9600 baudios
}
void loop() {
  while (Serial.available() > 0) {
  
    char c = Serial.read();
    // Detectar fin de línea (Enter)
    
    if (c == '\n' || c == '\r') {
      if (index > 0) {           // Solo procesar si hay datos
      
        buffer[index] = '\0';    // Terminar string
        
        index = 0;
        
        int numero = atoi(buffer);
        if (numero > 0) {
          int suma = 0;
          int impar = 1;
          for (int i = 0; i < numero; i++) {
            suma += impar;
            impar += 2;
          }
          Serial.println(suma);  // Enviar resultado
        }
        // Si no es válido, simplemente lo ignora
      }
    } else {
      if (index < sizeof(buffer) - 1) {
        buffer[index++] = c;
      }
    }
  }
}
