<script lang="ts">
	import { base } from '$app/paths';
	import { fly } from 'svelte/transition';
</script>

<svelte:head>
	<title>Terms and Conditions | AxelBase Precision Torque</title>
	<meta name="description" content="Read the Terms and Conditions for using the AxelBase Ft-lb to Nm Precision Torque Converter." />
	<meta property="og:title" content="Terms and Conditions | AxelBase Precision Torque" />
	<meta property="og:description" content="Read the Terms and Conditions for using the AxelBase Ft-lb to Nm Precision Torque Converter." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout" in:fly={{ y: 20, duration: 800 }}>
	<nav class="breadcrumbs mb-4" aria-label="breadcrumb">
		<a href="{base}/">Home</a>
		<span class="separator">/</span>
		<span class="current">Terms & Conditions</span>
	</nav>

	<article class="prose-card shadow-lg border-0">
		<header class="post-header text-center border-bottom pb-4 mb-5">
			<div class="terms-icon mb-3">
				<svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" class="text-secondary"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="16" y1="13" x2="8" y2="13"></line><line x1="16" y1="17" x2="8" y2="17"></line><polyline points="10 9 9 9 8 9"></polyline></svg>
			</div>
			<h1 class="display-5 fw-bold">Terms and Conditions</h1>
			<p class="post-meta mb-0">Effective Date: April 20, 2026</p>
		</header>
		
		<div class="content-body">
			<p class="lead">By using this free, client-side utility, you agree to the following terms. We’ve kept it simple because we value your time and clarity.</p>

			<div class="summary-box my-5">
				<h4 class="h5 fw-bold mb-3">The Basics</h4>
				<ul class="list-unstyled mb-0">
					<li class="mb-2">🔹 <strong>Free to use</strong> for personal and professional work.</li>
					<li class="mb-2">🔹 <strong>"As Is"</strong> — We strive for 100% accuracy, but verify critical results.</li>
					<li class="mb-2">🔹 <strong>Stay Respectful</strong> — Don't scrape or misuse the hosting platform.</li>
				</ul>
			</div>

			<h2>1. Description of Service</h2>
			<p>The <strong>AxelBase</strong> Ft-lb to Nm Converter is a lightweight, browser-based tool providing live bidirectional conversion with twenty-decimal precision. All processing occurs locally. The tool is provided free of charge without any warranty.</p>

			<h2>2. Acceptable Use</h2>
			<p>You may use this converter for personal, educational, or professional purposes. You agree not to misuse the tool, attempt to reverse-engineer it, or harm the hosting platform. This tool is an assistant and should not replace professional engineering judgment or calibrated instruments.</p>

			<h2>3. Accuracy and Limitations</h2>
			<p>While we use the precise factor of <strong>1.3558179483314004</strong>, results are for convenience. Always verify values against official sources for high-stakes applications. We are not liable for losses resulting from the use of converted figures.</p>

			<h2>4. Intellectual Property</h2>
			<p>The design, layout, and code are the property of the developer. You may not copy or commercially exploit the tool without prior permission, except for personal use.</p>

			<h2>5. Disclaimer & Liability</h2>
			<p>The tool is offered <strong>“as is”</strong>. To the fullest extent permitted by law, we shall not be liable for any damages arising from your use of the tool. Use at your own risk.</p>

			<h2>6. Governing Law</h2>
			<p>These terms are governed by the laws of the developer's jurisdiction. Any disputes shall be resolved in the appropriate local courts.</p>
		</div>
		
		<footer class="post-footer">
			<div class="italic-note">
				By using this tool, you acknowledge that you have read and agreed to these terms.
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

	.content-body h2 {
		font-size: 1.5rem;
		margin-top: 2.5rem;
		color: var(--brand-chestnut);
		font-weight: 700;
	}

	.lead {
		font-size: 1.3rem;
		color: #555;
		font-weight: 500;
		margin-bottom: 2.5rem;
	}

	/* Summary Box */
	.summary-box {
		background: #f8f9fa;
		border-radius: 24px;
		padding: 2rem;
		border: 1px solid #eee;
	}

	.italic-note {
		display: flex;
		align-items: center;
		justify-content: center;
		font-style: italic;
		color: #6c757d;
		margin-top: 4rem;
		padding: 2rem;
		background: #fdfdfd;
		border-radius: 20px;
		text-align: center;
		border: 1px dashed #dee2e6;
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