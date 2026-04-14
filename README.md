<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulador Físico Avanzado - Puente Basculante</title>
    <style>
        body { font-family: 'Segoe UI', system-ui, sans-serif; background-color: #eef2f5; margin: 0; padding: 20px; display: flex; flex-direction: column; align-items: center; }
        h1 { color: #2c3e50; text-align: center; margin-bottom: 20px; }
        .app-container { background: #ffffff; padding: 25px; border-radius: 12px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 100%; max-width: 1000px; }
        .layout-grid { display: grid; grid-template-columns: 1fr 300px; gap: 20px; margin-bottom: 20px; }
        .canvas-wrapper { background-color: #f8fbff; border: 2px solid #b0bec5; border-radius: 8px; overflow: hidden; position: relative; }
        canvas { display: block; width: 100%; height: auto; }
        
        /* Paneles */
        .panel { background: #fafafa; border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px; margin-bottom: 15px; }
        .panel h3 { margin-top: 0; color: #34495e; border-bottom: 2px solid #ececec; padding-bottom: 8px; font-size: 16px; }
        
        /* Telemetría */
        .telemetry p { margin: 8px 0; font-size: 14px; display: flex; justify-content: space-between; align-items: center;}
        .telemetry .value { font-family: monospace; font-weight: bold; font-size: 15px; color: #1976d2; background: #e3f2fd; padding: 2px 6px; border-radius: 4px; }
        .alert { color: #d32f2f; font-weight: bold; }
        
        /* Controles */
        .control-group { margin-bottom: 15px; }
        .control-group label { display: flex; justify-content: space-between; font-weight: 600; font-size: 13px; color: #555; margin-bottom: 5px; }
        input[type="range"] { width: 100%; cursor: pointer; }
        
        /* Leyenda de Colores */
        .legend { display: flex; gap: 15px; justify-content: center; font-size: 12px; padding: 10px; background: #fff; border: 1px solid #ddd; border-radius: 6px;}
        .legend-item { display: flex; align-items: center; gap: 5px; }
        .color-box { width: 16px; height: 16px; border-radius: 3px; }
        
        .docs { font-size: 13px; color: #666; line-height: 1.5; }
        .docs code { background: #eee; padding: 2px 4px; border-radius: 3px; color: #d84315; }
    </style>
</head>
<body>

<h1>Análisis Físico Dinámico - Puente Basculante</h1>

<div class="app-container">
    <div class="layout-grid">
        <div class="canvas-wrapper">
            <canvas id="simCanvas" width="700" height="450"></canvas>
            <div class="legend">
                <strong>Esfuerzo Estructural:</strong>
                <div class="legend-item"><div class="color-box" style="background: #2196f3;"></div> Mínimo</div>
                <div class="legend-item"><div class="color-box" style="background: #ffc107;"></div> Moderado</div>
                <div class="legend-item"><div class="color-box" style="background: #f44336;"></div> Crítico / Extremo</div>
            </div>
        </div>

        <div class="sidebar">
            <div class="panel telemetry">
                <h3>Telemetría en Tiempo Real</h3>
                <p>Torque Brazo (Caída): <span class="value" id="valTorqueArm">0 kN·m</span></p>
                <p>Torque Contrapeso (Alza): <span class="value" id="valTorqueCw">0 kN·m</span></p>
                <p>Torque Neto Estático: <span class="value" id="valTorqueNet">0 kN·m</span></p>
                <hr style="border: 0; border-top: 1px solid #ddd; margin: 10px 0;">
                <p>Fuerza Normal Pivote: <span class="value" id="valNormalForce">0 kN</span></p>
                <p>Fricción Dinámica: <span class="value" id="valFriction">0 kN·m</span></p>
                <hr style="border: 0; border-top: 1px solid #ddd; margin: 10px 0;">
                <p>Tensión del Cable: <span class="value" id="valTension">0 kN</span></p>
                <p><strong>Torque Motor Req.:</strong> <span class="value" style="color:#d32f2f" id="valMotorTorque">0 kN·m</span></p>
                <p id="statusAlert" class="alert" style="text-align: center; margin-top: 10px;"></p>
            </div>

            <div class="panel controls">
                <h3>Parámetros del Sistema</h3>
                
                <div class="control-group">
                    <label>Ángulo de Elevación <span><span id="lblAngle">0</span>°</span></label>
                    <input type="range" id="inpAngle" min="0" max="85" value="0">
                </div>
                
                <div class="control-group">
                    <label>Masa del Brazo (L=48m) <span><span id="lblArmMass">500</span> t</span></label>
                    <input type="range" id="inpArmMass" min="300" max="2000" step="50" value="500">
                </div>

                <div class="control-group">
                    <label>Masa Contrapeso (Cola=12m) <span><span id="lblCwMass">800</span> t</span></label>
                    <input type="range" id="inpCwMass" min="0" max="3000" step="50" value="800">
                </div>

                <div class="control-group">
                    <label>Altura Torre Central (H) <span><span id="lblTower">32</span> m</span></label>
                    <input type="range" id="inpTower" min="20" max="60" step="1" value="32">
                </div>
            </div>
        </div>
    </div>

    <div class="panel docs">
        <h3>Documentación del Motor Físico</h3>
        <p><strong>1. Torque Estático:</strong> El brazo (L=48m) genera un torque que intenta bajar el puente: <code>Ta = Masa_Brazo * g * (L/2) * cos(θ)</code>. La cola del puente (L_cola=12m) sostiene un contrapeso que genera un torque opuesto: <code>Tc = Masa_Cw * g * L_cola * cos(θ)</code>.</p>
        <p><strong>2. Fricción Dinámica:</strong> No usamos fricción constante. Calculamos la Tensión del Cable (<code>T</code>) necesaria para vencer el Torque Neto. Luego, sumamos vectorialmente todas las fuerzas en el pasador del pivote (Peso Brazo ↓, Peso Cw ↓, Componentes X e Y del Cable). La magnitud de esta fuerza resultante es la <strong>Fuerza Normal (Fn)</strong>. La fricción en el eje es <code>Tfric = Coeficiente * Fn</code>.</p>
        <p><strong>3. Torque del Motor:</strong> Es el esfuerzo final que debe hacer la maquinaria. <code>Motor = Torque Neto Estático + Torque de Fricción</code>. Si el contrapeso es demasiado pesado, el Torque Neto se vuelve negativo (el puente quiere abrirse solo) y el motor tiene que frenar o tirar hacia abajo.</p>
    </div>
</div>

<script>
    // --- Referencias al DOM ---
    const canvas = document.getElementById('simCanvas');
    const ctx = canvas.getContext('2d');
    
    const inpAngle = document.getElementById('inpAngle');
    const inpArmMass = document.getElementById('inpArmMass');
    const inpCwMass = document.getElementById('inpCwMass');
    const inpTower = document.getElementById('inpTower');

    const displays = {
        angle: document.getElementById('lblAngle'),
        armMass: document.getElementById('lblArmMass'),
        cwMass: document.getElementById('lblCwMass'),
        tower: document.getElementById('lblTower'),
        
        tArm: document.getElementById('valTorqueArm'),
        tCw: document.getElementById('valTorqueCw'),
        tNet: document.getElementById('valTorqueNet'),
        normalForce: document.getElementById('valNormalForce'),
        friction: document.getElementById('valFriction'),
        tension: document.getElementById('valTension'),
        motor: document.getElementById('valMotorTorque'),
        alert: document.getElementById('statusAlert')
    };

    // --- Constantes del Diseño Geométrico ---
    const g = 9.81; // Gravedad m/s^2
    const L_arm = 48; // Longitud del brazo basculante (metros)
    const L_tail = 12; // Longitud de la cola donde va el contrapeso (metros)
    const mu_pivot = 0.1; // Coeficiente de fricción efectivo del pivote (metros, incluye radio del eje)

    // Valores para escala de colores (basados en máximos esperados para 2000t sin contrapeso)
    const MAX_TENSION = 15000000; // N
    const MAX_TORQUE = 400000000; // N*m

    function formatKN(newtons) {
        return (newtons / 1000).toLocaleString('es-ES', {minimumFractionDigits: 1, maximumFractionDigits: 1}) + ' kN';
    }
    function formatKNm(newtonMeters) {
        return (newtonMeters / 1000).toLocaleString('es-ES', {minimumFractionDigits: 1, maximumFractionDigits: 1}) + ' kN·m';
    }

    function calculatePhysics() {
        // 1. Leer parámetros del usuario
        const theta_deg = parseFloat(inpAngle.value);
        const theta_rad = theta_deg * Math.PI / 180;
        
        const mass_arm_kg = parseFloat(inpArmMass.value) * 1000;
        const mass_cw_kg = parseFloat(inpCwMass.value) * 1000;
        const h_tower = parseFloat(inpTower.value);

        // 2. Fuerzas de Gravedad (Pesos)
        const W_arm = mass_arm_kg * g;
        const W_cw = mass_cw_kg * g;

        // 3. Torques Estáticos (Alrededor del pivote)
        // Brazo intenta abrir (caer) -> Positivo
        const torque_arm = W_arm * (L_arm / 2) * Math.cos(theta_rad);
        
        // Contrapeso intenta cerrar (elevar) -> Negativo
        const torque_cw = W_cw * L_tail * Math.cos(theta_rad);
        
        // Torque Neto Estático
        const torque_net = torque_arm - torque_cw;

        // 4. Geometría del Cable y Tensión
        // Posición del extremo del brazo
        const end_x = L_arm * Math.cos(theta_rad);
        const end_y = L_arm * Math.sin(theta_rad);
        
        // Vector del cable (desde extremo del brazo hacia la torre en 0, H)
        const cable_dx = 0 - end_x; // Tira hacia atrás (negativo)
        const cable_dy = h_tower - end_y; // Tira hacia arriba
        const L_cable = Math.sqrt(cable_dx*cable_dx + cable_dy*cable_dy);

        // Distancia perpendicular del cable al pivote: d = (L * H * cos(theta)) / L_cable
        const d_perp = (L_arm * h_tower * Math.cos(theta_rad)) / L_cable;

        // Calcular tensión para equilibrar el torque neto
        let tension = 0;
        let bridge_falling = false;

        if (torque_net > 0) {
            // El puente cae, el cable debe tirar
            tension = torque_net / d_perp;
            bridge_falling = true;
        } else {
            // El contrapeso gana, el puente se levanta solo. Tensión 0.
            tension = 0; 
            bridge_falling = false;
        }

        // 5. Fuerza Normal en el Pivote (para calcular fricción dinámica)
        // Componentes de la tensión del cable
        const Tx = tension * (cable_dx / L_cable); // Negativo (tira hacia la izquierda)
        const Ty = tension * (cable_dy / L_cable); // Positivo (tira hacia arriba)

        // Suma de fuerzas en el pivote
        // Eje X: Solo la tensión tira en X, el pivote debe reaccionar. Rx = -Tx
        const pivot_Rx = Math.abs(Tx);
        
        // Eje Y: Pesos hacia abajo (-), Tensión hacia arriba (+). Reacción del pivote Ry equilibra.
        // Ty + Ry - W_arm - W_cw = 0 => Ry = W_arm + W_cw - Ty
        const pivot_Ry = Math.abs(W_arm + W_cw - Ty);

        // Fuerza normal total resultante en el pasador del pivote
        const normal_force = Math.sqrt(pivot_Rx*pivot_Rx + pivot_Ry*pivot_Ry);

        // 6. Torque de Fricción
        const torque_friction = normal_force * mu_pivot;

        // 7. Torque Motor Requerido
        let motor_torque = 0;
        if (bridge_falling) {
            // Motor debe vencer gravedad neta + fricción
            motor_torque = torque_net + torque_friction;
        } else {
            // Motor debe empujar hacia ABAJO (o frenar el contrapeso) venciendo la fricción
            // torque_net es negativo aquí.
            motor_torque = torque_net + torque_friction; 
            // Si motor_torque sigue siendo negativo, significa que el motor debe hacer esfuerzo para retener.
        }

        return {
            theta_rad, end_x, end_y, cable_dx, cable_dy, L_cable, h_tower,
            torque_arm, torque_cw, torque_net,
            tension, normal_force, torque_friction, motor_torque,
            bridge_falling
        };
    }

    function getColorForValue(val, maxVal) {
        let ratio = Math.abs(val) / maxVal;
        ratio = Math.min(1, Math.max(0, ratio)); // Clamp 0-1
        
        // Azul (0) -> Amarillo (0.5) -> Rojo (1)
        let r, g, b;
        if (ratio < 0.5) {
            let pct = ratio * 2;
            r = Math.floor(33 + (255 - 33) * pct);
            g = Math.floor(150 + (193 - 150) * pct);
            b = Math.floor(243 + (7 - 243) * pct);
        } else {
            let pct = (ratio - 0.5) * 2;
            r = 255;
            g = Math.floor(193 + (67 - 193) * pct);
            b = Math.floor(7 + (54 - 7) * pct);
        }
        return `rgb(${r},${g},${b})`;
    }

    function updateUIAndDraw() {
        // Actualizar etiquetas de UI
        displays.angle.innerText = inpAngle.value;
        displays.armMass.innerText = inpArmMass.value;
        displays.cwMass.innerText = inpCwMass.value;
        displays.tower.innerText = inpTower.value;

        // Calcular Física
        const sim = calculatePhysics();

        // Actualizar Telemetría
        displays.tArm.innerText = formatKNm(sim.torque_arm);
        displays.tCw.innerText = formatKNm(sim.torque_cw);
        displays.tNet.innerText = formatKNm(sim.torque_net);
        displays.normalForce.innerText = formatKN(sim.normal_force);
        displays.friction.innerText = formatKNm(sim.torque_friction);
        displays.tension.innerText = formatKN(sim.tension);
        displays.motor.innerText = formatKNm(Math.abs(sim.motor_torque));

        if (!sim.bridge_falling && sim.torque_net < 0) {
            displays.alert.innerText = "⚠️ PELIGRO: Contrapeso excesivo. El puente se abre solo. Tensión 0. El motor debe retener la caída.";
            displays.tNet.style.color = "#d32f2f";
        } else {
            displays.alert.innerText = "";
            displays.tNet.style.color = "#1976d2";
        }

        // --- DIBUJO EN CANVAS ---
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        
        // Transformación y Escala
        const scale = 7; // Pixeles por metro
        const pivot_px_x = 250; // Posición X del pivote en el canvas
        const pivot_px_y = canvas.height - 60; // Posición Y del pivote
        
        const h_tower_px = sim.h_tower * scale;
        const L_arm_px = L_arm * scale;
        const L_tail_px = L_tail * scale;

        // 1. Suelo
        ctx.fillStyle = '#cfd8dc';
        ctx.fillRect(0, pivot_px_y + 20, canvas.width, canvas.height);
        ctx.strokeStyle = '#90a4ae';
        ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(0, pivot_px_y + 20); ctx.lineTo(canvas.width, pivot_px_y + 20); ctx.stroke();

        // 2. Torre Central
        ctx.fillStyle = '#78909c';
        ctx.beginPath();
        ctx.moveTo(pivot_px_x - 15, pivot_px_y + 20);
        ctx.lineTo(pivot_px_x - 5, pivot_px_y - h_tower_px);
        ctx.lineTo(pivot_px_x + 5, pivot_px_y - h_tower_px);
        ctx.lineTo(pivot_px_x + 15, pivot_px_y + 20);
        ctx.fill();

        // 3. Brazo y Contrapeso (Rotados)
        ctx.save();
        ctx.translate(pivot_px_x, pivot_px_y);
        ctx.rotate(-sim.theta_rad); // Rotación inversa porque Y crece hacia abajo en Canvas

        // Color de estrés del motor/brazo
        const motorColor = getColorForValue(Math.abs(sim.motor_torque), MAX_TORQUE);
        
        // Cola (Contrapeso)
        ctx.fillStyle = '#546e7a';
        ctx.fillRect(-L_tail_px, -6, L_tail_px, 12);
        
        // Bloque del Contrapeso (Tamaño visual según masa)
        const cwSize = 10 + (parseFloat(inpCwMass.value) / 3000) * 30;
        ctx.fillStyle = '#37474f';
        ctx.fillRect(-L_tail_px - cwSize/2, -cwSize/2, cwSize, cwSize);

        // Brazo Principal
        ctx.fillStyle = motorColor;
        ctx.fillRect(0, -8, L_arm_px, 16);
        
        // Indicador del CG del brazo
        ctx.fillStyle = '#fff';
        ctx.beginPath(); ctx.arc(L_arm_px / 2, 0, 4, 0, Math.PI*2); ctx.fill();

        ctx.restore(); // Volver al sistema de coordenadas normal

        // 4. Cable de Tracción
        const end_canvas_x = pivot_px_x + L_arm_px * Math.cos(sim.theta_rad);
        const end_canvas_y = pivot_px_y - L_arm_px * Math.sin(sim.theta_rad);
        const tower_top_x = pivot_px_x;
        const tower_top_y = pivot_px_y - h_tower_px;

        const tensionColor = getColorForValue(sim.tension, MAX_TENSION);
        
        ctx.strokeStyle = tensionColor;
        ctx.lineWidth = sim.tension === 0 ? 1 : 4; // Si no hay tensión, dibujar hilo delgado
        if(sim.tension === 0) ctx.setLineDash([5, 5]); else ctx.setLineDash([]);
        
        ctx.beginPath();
        ctx.moveTo(tower_top_x, tower_top_y);
        ctx.lineTo(end_canvas_x, end_canvas_y);
        ctx.stroke();
        ctx.setLineDash([]); // Reset dash

        // 5. Pivote Central (Color según estrés de fuerza normal)
        const pivotColor = getColorForValue(sim.normal_force, MAX_TENSION * 2);
        ctx.fillStyle = pivotColor;
        ctx.strokeStyle = '#263238';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.arc(pivot_px_x, pivot_px_y, 10, 0, Math.PI*2);
        ctx.fill();
        ctx.stroke();
    }

    // --- Listeners ---
    inpAngle.addEventListener('input', updateUIAndDraw);
    inpArmMass.addEventListener('input', updateUIAndDraw);
    inpCwMass.addEventListener('input', updateUIAndDraw);
    inpTower.addEventListener('input', updateUIAndDraw);

    // Inicialización
    updateUIAndDraw();
</script>

</body>
</html>
