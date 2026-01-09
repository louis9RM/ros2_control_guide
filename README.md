# Guía Profesional de Arquitectura ROS 2 Control

## 1. Introducción a ROS 2 Control

`ros2_control` es el marco de trabajo (framework) estándar en ROS 2 para la gestión y control de robots en tiempo real. Actúa como capas de abstracción que desacoplan el hardware del robot de los algoritmos de control de alto nivel, permitiendo reutilizar controladores (como el `diff_drive_controller` o `joint_trajectory_controller`) en diferentes robots sin modificar el código fuente.

Su arquitectura se basa en el ciclo de control en tiempo real:
**Read (Leer Hardware) -> Update (Ejecutar Controladores) -> Write (Escribir al Hardware)**

---

## 2. Controller Manager (El Gerente)

El **Controller Manager** (`controller_manager`) es el componente central y orquestador del sistema. Es un nodo de ROS 2 con las siguientes responsabilidades críticas:

*   **Ciclo de Vida (Lifecycle Management):** Gestiona la máquina de estados de los controladores (Unconfigured, Inactive, Active, Finalized). Carga, configura, activa, desactiva y descarga controladores bajo demanda.
*   **Gestión de Recursos (Resource Management):** Garantiza la exclusividad en el acceso al hardware. Evita conflictos asegurando que dos controladores no intenten escribir en el mismo comando de una articulación (joint) simultáneamente.
*   **Bucle de Control (Control Loop):** Ejecuta el ciclo `update()` de todos los controladores activos a una frecuencia determinista y estricta (por ejemplo, 100Hz o 1kHz).
*   **Interfaces:** Proporciona servicios ROS (`/controller_manager/load_controller`, `list_controllers`, `switch_controllers`) para que herramientas externas (como `ros2 control` CLI o scripts de lanzamiento) interactúen con el sistema.

---

## 3. Controllers (Los Empleados)

Los **Controladores** son plugins que implementan la lógica de control. Leen el estado del robot, calcular comandos y los envían. Se pueden clasificar en varias categorías según su función:

### A. Broadcasters (Reporteros)
No ejercen control, solo publican datos de sensores al sistema ROS.
*   **`joint_state_broadcaster`**: **Esencial**. Lee las posiciones/velocidades de las articulaciones y las publica en `/joint_states`.
*   **`imu_sensor_broadcaster`**: Publica datos de Unidades de Medición Inercial (IMU).
*   **`force_torque_sensor_broadcaster`**: Publica fuerzas y torques detectados.
*   **`pose_broadcaster`**: Publica la pose estimada del robot.

### B. Mobile Base Controllers (Locomoción)
Especializados en cinemática de vehículos con ruedas.
*   **`diff_drive_controller`**: Para robots de tracción diferencial (2 ruedas motrices independientes). Calcula la odometría y recibe comandos `Twist` (velocidad lineal y angular).
*   **`ackermann_steering_controller`**: Para vehículos tipo coche (dirección en ruedas delanteras).
*   **`mecanum_drive_controller`**: Para robots omnidireccionales con ruedas Mecanum.
*   **`tricycle_controller`**: Para cinemática de triciclo.
*   **`bicycle_steering_controller`**: Para vehículos de dos ruedas en línea (bicicletas/motos).

### C. Manipulator / Trajectory Controllers (Brazos Robóticos)
Diseñados para ejecutar movimientos complejos suavizados en el tiempo.
*   **`joint_trajectory_controller`**: El estándar para brazos robóticos. Recibe trayectorias compuestas por múltiples puntos de paso (waypoints) con tiempos asociados e interpola (splines) para generar un movimiento fluido. Se integra con **MoveIt 2**.

### D. Direct Command Controllers (Control Directo)
Permiten enviar comandos "crudos" a las interfaces de hardware.
*   **`forward_command_controller`**: Envía un comando único a un grupo de articulaciones.
*   **`position_controllers`**: Alias/grupo para enviar posiciones.
*   **`velocity_controllers`**: Alias/grupo para enviar velocidades.
*   **`effort_controllers`**: Alias/grupo para enviar esfuerzos (torques/fuerzas).

### E. Otros / Avanzados
*   **`admittance_controller`**: Implementa control de admitancia, permitiendo que el robot "ceda" o reaccione a fuerzas externas (compliance).
*   **`pid_controller`**: Implementación genérica de un controlador Proporcional-Integral-Derivativo.
*   **`gpio_controllers`**: Control de Entradas/Salidas de Propósito General (GPIO) para activar relés, luces, ventosas, etc.

---

## 4. Hardware Interface (La Capa de Hardware)

Este componente es el **puente** entre el software ROS y el mundo físico o simulado. Define qué recursos (motores, sensores) están disponibles. Se clasifica en tres tipos principales en el URDF (`ros2_control` tag):

### Tipos de Interfaz
1.  **System**: Para sistemas complejos de múltiples grados de libertad acoplados, como un brazo robótico, un robot humanoide o una base móvil completa. Es el tipo más común.
2.  **Sensor**: Solo lectura. Para componentes que solo aportan datos, como un LIDAR, una cámara (a nivel de señales), sensores de fuerza externos, etc.
3.  **Actuator**: Para un actuador simple de 1 grado de libertad (menos común hoy en día, `System` suele preferirse).

### Interfaces de Comando y Estado
Dentro de la Hardware Interface, se definen las "interfaces" específicas (las señales):
*   **State Interfaces (Lectura):** Lo que el hardware reporta (ej. `position`, `velocity`, `effort` real del motor).
*   **Command Interfaces (Escritura):** Lo que podemos mandar al hardware (ej. `position` objetivo, `velocity` objetivo).

### Plugins Comunes
*   **`MockSystem` / `FakeSystem`**: Simulación simple para pruebas sin física real.
*   **`GazeboSystem` (gazbo_ros2_control)**: Plugin que conecta con el simulador Gazebo Classic o Ignition/Gazebo.
*   **Plugins Reales**: Drivers escritos en C++ específicos para el hardware (ej. `dynamixel_hardware`, `kuka_hardware`, `ethercat_driver`).
