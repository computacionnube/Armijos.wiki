Revisar las propiedades y eventos de la clase DataGridView.
El control DataGridView está diseñado para ser una solución completa para mostrar datos tabulares con formularios de Windows. 
Altamente configurable y extensible, y proporciona muchas propiedades, métodos y eventos para personalizar su apariencia y comportamiento.
El control DataGridView proporciona una tabla personalizable para mostrar datos.
La clase DataGridView permite la personalización de celdas, filas, columnas y bordes mediante el uso de propiedades como DefaultCellStyle, ColumnHeadersDefaultCellStyle, CellBorderStyle y GridColor. 
Puede usar un control DataGridView para mostrar datos con o sin un origen de datos subyacente. Sin especificar un origen de datos, puede crear columnas y filas que contengan datos y agregarlos directamente a DataGridView usando las propiedades Filas y Columnas. También puede usar la colección Filas para acceder a los objetos DataGridViewRow y la propiedad DataGridViewRow.Cells para leer o escribir valores de celda directamente. 
El indexador del elemento [String, Int32] también proporciona acceso directo a las celdas.
Para conectar un control DataGridView a datos:
Implementar un método para controlar los detalles de recuperación de los datos. El siguiente ejemplo de código implementa un GetData método que inicializa un SqlDataAdaptery lo usa para rellenar un DataTable. A continuación, enlaza la DataTable a la BindingSource.


