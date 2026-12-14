  /* Map */
  .map-wrap{
    margin-top:24px;border:1px solid var(--line);border-radius:16px;overflow:hidden;
    position:relative;display:block;
  }
  .map-wrap img{display:block;width:100%;height:auto}
  .map-wrap .map-overlay{
    position:absolute;inset:0;display:flex;align-items:flex-end;
    background:linear-gradient(to top,rgba(14,17,22,.75),transparent 55%);
    padding:20px;transition:.2s;
  }
  .map-wrap:hover .map-overlay{background:linear-gradient(to top,rgba(14,17,22,.9),transparent 55%)}
  .map-overlay .map-pin{
    display:inline-flex;align-items:center;gap:10px;font-weight:600;font-size:15px;
    background:var(--accent);color:#04121f;padding:12px 20px;border-radius:10px;
  }
  .map-actions{display:flex;gap:14px;flex-wrap:wrap;margin-top:18px}
  .addr-line{display:flex;align-items:flex-start;gap:10px;margin-bottom:8px;color:var(--muted);font-size:15px}
  .addr-line b{color:var(--text);font-weight:600}
