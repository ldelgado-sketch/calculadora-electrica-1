<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#0B1D45">
    <title>Calculadora eléctrica</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main class="calculator">
        <header class="calculator-header">
            <p class="eyebrow">HERRAMIENTA ELÉCTRICA</p>
            <h1>Calculadora <span>eléctrica</span></h1>
            <p class="intro">Ingresa dos valores conocidos para calcular el tercero y la potencia del circuito.</p>
        </header>

        <section class="calculator-panel" aria-label="Calculadora basada en la ley de Ohm">
            <div class="formula-banner">
                <span>LEY DE OHM</span>
                <strong>V = I × R</strong>
                <span class="formula-divider" aria-hidden="true"></span>
                <strong>P = V × I</strong>
            </div>

            <form id="calculator-form" novalidate>
                <div class="input-grid">
                    <div class="input-group">
                        <label for="voltage">Voltaje <span>(V)</span></label>
                        <div class="input-wrap">
                            <input id="voltage" name="voltage" type="number" min="0" step="any" placeholder="Ej. 12" inputmode="decimal">
                            <span class="unit" aria-hidden="true">V</span>
                        </div>
                    </div>
                    <div class="input-group">
                        <label for="current">Corriente <span>(I)</span></label>
                        <div class="input-wrap">
                            <input id="current" name="current" type="number" min="0" step="any" placeholder="Ej. 2" inputmode="decimal">
                            <span class="unit" aria-hidden="true">A</span>
                        </div>
                    </div>
                    <div class="input-group">
                        <label for="resistance">Resistencia <span>(R)</span></label>
                        <div class="input-wrap">
                            <input id="resistance" name="resistance" type="number" min="0" step="any" placeholder="Ej. 6" inputmode="decimal">
                            <span class="unit" aria-hidden="true">Ω</span>
                        </div>
                    </div>
                </div>

                <p class="message" id="message" role="alert" aria-live="polite"></p>
                <div class="actions">
                    <button class="calculate-button" type="submit">Calcular <span aria-hidden="true">→</span></button>
                    <button class="reset-button" id="reset-button" type="reset">Limpiar</button>
                </div>
            </form>

            <section class="results" id="results" aria-labelledby="results-title" aria-live="polite" hidden>
                <div class="results-heading">
                    <h2 id="results-title">Resultados</h2>
                    <span class="results-badge">CIRCUITO</span>
                </div>
                <div class="result-grid">
                    <article class="result-card">
                        <span>Voltaje</span>
                        <strong id="result-voltage">—</strong>
                        <small>V</small>
                    </article>
                    <article class="result-card">
                        <span>Corriente</span>
                        <strong id="result-current">—</strong>
                        <small>A</small>
                    </article>
                    <article class="result-card">
                        <span>Resistencia</span>
                        <strong id="result-resistance">—</strong>
                        <small>Ω</small>
                    </article>
                    <article class="result-card result-power">
                        <span>Potencia</span>
                        <strong id="result-power">—</strong>
                        <small>W</small>
                    </article>
                </div>
            </section>
            <p class="note">Usa valores mayores que cero. Se deben ingresar exactamente dos magnitudes.</p>
        </section>
        <footer class="calculator-footer">ELECTRICIDAD · CÁLCULO DE CIRCUITOS</footer>
    </main>

    <script>
        const form = document.getElementById("calculator-form");
        const inputs = {
            voltage: document.getElementById("voltage"),
            current: document.getElementById("current"),
            resistance: document.getElementById("resistance")
        };
        const message = document.getElementById("message");
        const results = document.getElementById("results");

        form.addEventListener("submit", (event) => {
            event.preventDefault();
            const values = Object.fromEntries(
                Object.entries(inputs).map(([name, input]) => [
                    name,
                    input.value.trim() === "" ? null : Number(input.value)
                ])
            );
            const knownValues = Object.values(values).filter((value) => value !== null);

            results.hidden = true;
            if (knownValues.length !== 2 || knownValues.some((value) => !Number.isFinite(value) || value <= 0)) {
                message.textContent = "Ingresa exactamente dos valores numéricos mayores que cero.";
                return;
            }

            let { voltage, current, resistance } = values;
            if (voltage === null) voltage = current * resistance;
            else if (current === null) current = voltage / resistance;
            else resistance = voltage / current;

            const power = voltage * current;
            if ([voltage, current, resistance, power].some((value) => !Number.isFinite(value))) {
                message.textContent = "El resultado excede el rango que se puede calcular.";
                return;
            }

            message.textContent = "";
            document.getElementById("result-voltage").textContent = formatNumber(voltage);
            document.getElementById("result-current").textContent = formatNumber(current);
            document.getElementById("result-resistance").textContent = formatNumber(resistance);
            document.getElementById("result-power").textContent = formatNumber(power);
            results.hidden = false;
        });

        form.addEventListener("reset", () => {
            message.textContent = "";
            results.hidden = true;
        });

        function formatNumber(value) {
            return new Intl.NumberFormat("es", { maximumSignificantDigits: 8 }).format(value);
        }
    </script>
</body>
</html>
