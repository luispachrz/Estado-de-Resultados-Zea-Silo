# Estado-de-Resultados-Zea-Silo*
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Estado de Resultados — Empresa Zeasilo</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600&family=DM+Sans:wght@400;500&display=swap');
    *{box-sizing:border-box;margin:0;padding:0}
    body{font-family:'DM Sans',sans-serif;background:#ffffff;color:#1a1a1a}
    .wrap{padding:2rem 1.5rem;max-width:720px;margin:0 auto}
    .header{display:flex;align-items:center;justify-content:space-between;margin-bottom:2rem;padding-bottom:1.25rem;border-bottom:2px solid #c8a951}
    .brand{display:flex;align-items:center;gap:12px}
    .logo-circle{width:52px;height:52px;border-radius:50%;background:#fff9e6;border:2px solid #c8a951;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-weight:600;font-size:13px;color:#7a5f00;text-align:center;line-height:1.2}
    .doc-title{font-family:'Playfair Display',serif;font-size:22px;font-weight:600;color:#1a1a1a}
    .doc-sub{font-size:13px;color:#6b6b6b;margin-top:2px}
    .period-badge{background:#fff9e6;border:1px solid #c8a951;border-radius:20px;padding:6px 14px;font-size:12px;font-weight:500;color:#7a5f00}
    .summary-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:2rem}
    .metric{background:#f5f5f3;border-radius:8px;padding:14px 16px}
    .metric-label{font-size:12px;color:#6b6b6b;margin-bottom:6px;text-transform:uppercase;letter-spacing:.04em}
    .metric-val{font-size:18px;font-weight:500;color:#1a1a1a}
    .metric-val.green{color:#1D9E75}
    .metric-val.amber{color:#BA7517}
    .section-head{display:flex;align-items:center;gap:10px;margin-bottom:.75rem}
    .section-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0}
    .dot-green{background:#1D9E75}
    .dot-amber{background:#BA7517}
    .dot-red{background:#A32D2D}
    .section-label{font-family:'Playfair Display',serif;font-size:16px;font-weight:500;color:#1a1a1a}
    .section-tag{font-size:11px;background:#f5f5f3;border:0.5px solid #e0e0d8;border-radius:20px;padding:3px 10px;color:#6b6b6b;margin-left:auto}
    table{width:100%;border-collapse:collapse;font-size:13.5px}
    tr{border-bottom:0.5px solid #e8e8e4}
    td{padding:8px 4px;color:#1a1a1a}
    td:first-child{color:#6b6b6b;padding-left:8px}
    td:last-child{text-align:right;font-variant-numeric:tabular-nums;font-weight:500;padding-right:8px}
    .indent td:first-child{padding-left:22px;font-size:12.5px}
    .group-head td{font-weight:500;color:#1a1a1a;background:#f5f5f3}
    .group-head td:first-child{color:#1a1a1a}
    .subtotal td{font-weight:500;border-top:0.5px solid #d0d0c8}
    .subtotal td:last-child{color:#BA7517}
    .total-row td{font-weight:500;background:#fff9e6;color:#7a5f00;border-top:1.5px solid #c8a951}
    .result-block{border-radius:12px;border:0.5px solid #d0d0c8;overflow:hidden;margin-bottom:1.5rem}
    .result-row{display:flex;justify-content:space-between;align-items:center;padding:12px 16px;border-bottom:0.5px solid #e8e8e4}
    .result-row:last-child{border-bottom:none}
    .result-label{font-size:14px;color:#6b6b6b}
    .result-amt{font-size:14px;font-weight:500;font-variant-numeric:tabular-nums;color:#1a1a1a}
    .result-row.highlight{background:#f6fef9}
    .result-row.highlight .result-label{color:#0F6E56;font-weight:500}
    .result-row.highlight .result-amt{color:#1D9E75;font-size:18px}
    .result-row.tax{background:#fff9e6}
    .result-row.tax .result-label{color:#7a5f00}
    .result-row.tax .result-amt{color:#A32D2D}
    .footer{text-align:center;font-size:11px;color:#9b9b9b;margin-top:2rem;padding-top:1rem;border-top:0.5px solid #e8e8e4}
    .card-section{background:#ffffff;border:0.5px solid #e8e8e4;border-radius:12px;padding:1rem 1.25rem;margin-bottom:1.5rem}
  </style>
</head>
<body>
<div class="wrap">
  <div class="header">
    <div class="brand">
      <div class="logo-circle">Zea<br>silo</div>
      <div>
        <div class="doc-title">Estado de resultados</div>
        <div class="doc-sub">Empresa Zeasilo · Monto en CRC (₡)</div>
      </div>
    </div>
    <div class="period-badge">1er cuatrimestre 2026</div>
  </div>

  <div class="summary-grid">
    <div class="metric">
      <div class="metric-label">Ingresos totales</div>
      <div class="metric-val">₡4.316.000</div>
    </div>
    <div class="metric">
      <div class="metric-label">Costos y gastos</div>
      <div class="metric-val amber">₡2.134.476</div>
    </div>
    <div class="metric">
      <div class="metric-label">Utilidad neta</div>
      <div class="metric-val green">₡1.527.067</div>
    </div>
  </div>

  <div class="card-section">
    <div class="section-head">
      <div class="section-dot dot-green"></div>
      <div class="section-label">Ingresos</div>
      <div class="section-tag">3 conceptos</div>
    </div>
    <table>
      <tr class="indent"><td>Venta de silo por carreta — 1 ciclo (21,6)</td><td>₡2.592.000</td></tr>
      <tr class="indent"><td>Venta de silo por carreta — 2 ciclo (14)</td><td>₡1.680.000</td></tr>
      <tr class="indent"><td>Venta de insumos (4)</td><td>₡44.000</td></tr>
      <tr class="total-row"><td>Total ingresos · 39,6 carretas</td><td>₡4.316.000</td></tr>
    </table>
  </div>

  <div class="card-section">
    <div class="section-head">
      <div class="section-dot dot-amber"></div>
      <div class="section-label">Egresos — Costos directos</div>
    </div>
    <table>
      <tr class="group-head"><td colspan="2">Materia prima</td></tr>
      <tr class="indent"><td>Materia prima 1 ciclo</td><td>₡438.839</td></tr>
      <tr class="indent"><td>Materia prima 2 ciclo</td><td>₡108.587</td></tr>
      <tr class="subtotal"><td>Subtotal materia prima</td><td>₡547.426</td></tr>
      <tr style="height:4px"><td colspan="2"></td></tr>
      <tr class="group-head"><td colspan="2">Mano de obra</td></tr>
      <tr class="indent"><td>Mano de obra interna total</td><td>₡282.150</td></tr>
      <tr style="height:4px"><td colspan="2"></td></tr>
      <tr class="group-head"><td colspan="2">Equipo</td></tr>
      <tr class="indent"><td>Equipo 1 ciclo</td><td>₡165.999</td></tr>
      <tr class="indent"><td>Equipo 2 ciclo</td><td>₡211.371</td></tr>
      <tr class="subtotal"><td>Subtotal equipo</td><td>₡377.370</td></tr>
      <tr style="height:4px"><td colspan="2"></td></tr>
      <tr class="group-head"><td colspan="2">Cosecha</td></tr>
      <tr class="indent"><td>Cosecha 1 ciclo</td><td>₡203.280</td></tr>
      <tr class="indent"><td>Cosecha 2 ciclo</td><td>₡253.089</td></tr>
      <tr class="subtotal"><td>Subtotal cosecha</td><td>₡456.369</td></tr>
      <tr style="height:4px"><td colspan="2"></td></tr>
      <tr class="group-head"><td colspan="2">Alquiler</td></tr>
      <tr class="indent"><td>Alquiler 1 ciclo</td><td>₡58.332</td></tr>
      <tr class="indent"><td>Alquiler 2 ciclo</td><td>₡174.996</td></tr>
      <tr class="subtotal"><td>Subtotal alquiler</td><td>₡233.328</td></tr>
      <tr class="total-row"><td>Total costos directos</td><td>₡1.896.643</td></tr>
    </table>
  </div>

  <div class="card-section">
    <div class="section-head">
      <div class="section-dot dot-red"></div>
      <div class="section-label">Egresos — Gastos indirectos</div>
    </div>
    <table>
      <tr class="indent"><td>Presupuesto de marketing</td><td>₡0</td></tr>
      <tr class="indent"><td>Presupuesto plan social</td><td>₡81.768</td></tr>
      <tr class="indent"><td>Gasto administrativo OPE</td><td>₡47.700</td></tr>
      <tr class="indent"><td>Cumbre agroempresarial</td><td>₡103.465</td></tr>
      <tr class="indent"><td>Impresiones</td><td>₡1.900</td></tr>
      <tr class="indent"><td>Transporte</td><td>₡3.000</td></tr>
      <tr class="total-row"><td>Total gastos indirectos</td><td>₡237.833</td></tr>
    </table>
  </div>

  <div class="result-block">
    <div class="result-row">
      <div class="result-label">Total costos y gastos</div>
      <div class="result-amt">₡2.134.476</div>
    </div>
    <div class="result-row">
      <div class="result-label">Utilidad neta antes de impuestos</div>
      <div class="result-amt">₡2.181.524</div>
    </div>
    <div class="result-row tax">
      <div class="result-label">Impuesto sobre utilidad neta (30%)</div>
      <div class="result-amt">− ₡654.457</div>
    </div>
    <div class="result-row highlight">
      <div class="result-label">Utilidad neta después de impuestos</div>
      <div class="result-amt">₡1.527.067</div>
    </div>
  </div>

  <div class="footer">Empresa Zeasilo · Ensilaje de maíz · Período: enero – abril 2026 · Montos en colones costarricenses (CRC)</div>
</div>
</body>
</html>
