<script lang="ts">
	import { base } from '$app/paths';
	import { fly } from 'svelte/transition';
</script>

<svelte:head>
	<title>Privacy Policy | AxelBase Precision Torque</title>
	<meta name="description" content="Our Privacy Policy explains how the AxelBase Torque Converter protects your privacy with a strict client-side-only, no-data-collection policy." />
	<meta property="og:title" content="Privacy Policy | AxelBase Precision Torque" />
	<meta property="og:description" content="Our Privacy Policy explains how the AxelBase Torque Converter protects your privacy with a strict client-side-only, no-data-collection policy." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout" in:fly={{ y: 20, duration: 800 }}>
	<nav class="breadcrumbs mb-4" aria-label="breadcrumb">
		<a href="{base}/">Home</a>
		<span class="separator">/</span>
		<span class="current">Privacy Policy</span>
	</nav>

	<article class="prose-card shadow-lg border-0">
		<header class="post-header text-center border-bottom pb-4 mb-5">
			<div class="privacy-shield mb-3">
				<svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" class="text-success"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path></svg>
			</div>
			<h1 class="display-5 fw-bold">Privacy Policy</h1>
			<p class="post-meta mb-0">Effective Date: April 20, 2026</p>
		</header>
		
		<div class="content-body">
			<p class="lead">We operate on a strict <strong>privacy-first principle</strong>. Because this converter runs entirely in your browser, your data never leaves your device.</p>

			<div class="summary-box my-5">
				<h4 class="h5 fw-bold mb-3">Privacy at a Glance</h4>
				<div class="row g-3">
					<div class="col-6 col-md-3 text-center">
						<div class="status-icon success">✓</div>
						<div class="small">No Cookies</div>
					</div>
					<div class="col-6 col-md-3 text-center">
						<div class="status-icon success">✓</div>
						<div class="small">No Tracking</div>
					</div>
					<div class="col-6 col-md-3 text-center">
						<div class="status-icon success">✓</div>
						<div class="small">100% Offline Capable</div>
					</div>
					<div class="col-6 col-md-3 text-center">
						<div class="status-icon success">✓</div>
						<div class="small">No Backend Storage</div>
					</div>
				</div>
			</div>

			<p>Welcome to the <strong>Ft-lb to Nm Precision Torque Converter</strong>. This policy explains our commitment to zero data collection. All calculations happen locally on your device using JavaScript.</p>

			<h2>Information We Do Not Collect</h2>
			<p>We do not collect, store, transmit, or process any of the following:</p>
			<ul class="check-list">
				<li><strong>Personal Identifiable Information (PII)</strong> — No names, emails, or IDs.</li>
				<li><strong>Usage or Technical Data</strong> — No IP logging, browser fingerprinting, or device tracking.</li>
				<li><strong>Input Data</strong> — Torque values are processed in volatile memory and cleared on refresh.</li>
				<li><strong>Analytics</strong> — No Google Analytics, tracking pixels, or third-party monitoring.</li>
			</ul>

			<h2>How the Tool Works</h2>
			<p>Calculations are performed directly in your browser. The live bidirectional conversion and 20-decimal precision are <strong>client-side features</strong>. Your entries are not saved to any database. Closing the tab or refreshing the page clears all temporary data instantly.</p>

			<h2>Third-Party Services</h2>
			<p>This site utilizes Bootstrap via a public CDN for styling. These CDNs serve static files and do not track individual users on this site. No other third-party integrations (like ads or social widgets) are used.</p>

			<h2>Data Security & Compliance</h2>
			<p>Since we do not collect or store data, there is no risk of a data breach on our end. Because of our <strong>stateless architecture</strong>, this tool naturally complies with major privacy regulations including <strong>GDPR</strong> and <strong>CCPA</strong> by default.</p>

			<h2>Changes to This Policy</h2>
			<p>We may update this policy occasionally. Any changes will be posted here with a revised effective date. Continued use of the tool constitutes acceptance of our zero-collection practices.</p>
		</div>
		
		<footer class="post-footer">
			<div class="italic-note">
				This policy reflects our commitment to absolute data sovereignty. Your data is yours.
			</div>
		</footer>
	</article>
</div>

<style>
	.post-layout {
		max-width: 850px;
	}

	.breadcrumbs {
		font-size: 0.9rem;
	}
	.breadcrumbs a {
		color: var(--brand-chestnut);
		text-decoration: none;
		font-weight: 600;
	}
	.breadcrumbs .separator {
		margin: 0 10px;
		color: #dee2e6;
	}

	.prose-card {
		background: white;
		border-radius: 30px;
		padding: 4rem;
		line-height: 1.8;
	}

	.post-header h1 {
		color: var(--brand-chestnut);
	}

	.post-meta {
		color: #adb5bd;
		font-size: 0.9rem;
		font-weight: 500;
	}

	.content-body p {
		color: #444;
		margin-bottom: 1.5rem;
		font-size: 1.1rem;
	}

	.lead {
		font-size: 1.3rem;
		color: #555;
		font-weight: 500;
		margin-bottom: 2.5rem;
	}

	/* Summary Box */
	.summary-box {
		background: #f8fbf9;
		border: 1px solid #e9f5ed;
		border-radius: 24px;
		padding: 2rem;
	}
	.status-icon.success {
		width: 32px;
		height: 32px;
		background: #d4edda;
		color: #155724;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: 0 auto 0.5rem;
		font-weight: bold;
	}

	/* Check List */
	.check-list {
		list-style: none;
		padding-left: 0;
	}
	.check-list li {
		padding-left: 1.8rem;
		position: relative;
		margin-bottom: 0.8rem;
		color: #555;
	}
	.check-list li::before {
		content: "✓";
		position: absolute;
		left: 0;
		color: #28a745;
		font-weight: bold;
	}

	.italic-note {
		display: flex;
		align-items: center;
		justify-content: center;
		font-style: italic;
		color: #6c757d;
		margin-top: 4rem;
		padding: 2rem;
		background: #f8f9fa;
		border-radius: 20px;
		text-align: center;
	}

	@media (max-width: 768px) {
		.prose-card {
			padding: 2.5rem 1.5rem;
		}
		.display-5 {
			font-size: 2.2rem;
		}
	}
</style>