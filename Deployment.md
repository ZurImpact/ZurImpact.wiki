<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deployment</h1>
<h2>Infrastruktur</h2>

Komponente | Technologie
-- | --
Cluster | ZHAW Kubernetes
Cluster-Management | Rancher
CD / GitOps | ArgoCD
CI Pipeline | GitHub Actions


<hr>
<h2>Secrets &amp; Konfiguration</h2>
<p>Secrets werden als <strong>Kubernetes Secrets</strong> verwaltet und <strong>nicht</strong> im Repository gespeichert.</p>
<p>Für die GitHub Actions Pipeline werden Secrets unter:
<code>Repository → Settings → Secrets and variables → Actions</code> hinterlegt.</p></body></html><!--EndFragment-->
</body>
</html>