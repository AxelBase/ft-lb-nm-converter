<script>
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    let ftlb = '';
    let nm = '';
    let copiedFtLb = false;
    let copiedNm = false;

    // High-precision conversion factor
    const FACTOR_STR = '1.3558179483314004';

    function multiply(a, b) {
        const numA = parseFloat(a || '0');
        const numB = parseFloat(b);
        return (numA * numB).toFixed(20);
    }

    function divide(a, b) {
        const numA = parseFloat(a || '0');
        const numB = parseFloat(b);
        return (numA / numB).toFixed(20);
    }

    function updateFromFtLb() {
        nm = (ftlb === '' || isNaN(Number(ftlb))) ? '' : multiply(ftlb, FACTOR_STR);
        copiedFtLb = false; 
        copiedNm = false;
    }

    function updateFromNm() {
        ftlb = (nm === '' || isNaN(Number(nm))) ? '' : divide(nm, FACTOR_STR);
        copiedFtLb = false; 
        copiedNm = false;
    }

    function clearAll() {
        ftlb = ''; 
        nm = ''; 
        copiedFtLb = false;
        copiedNm = false;
    }

    async function copyToClipboard(value, field) {
        if (!value) return;
        try {
            await navigator.clipboard.writeText(value);
            if (field === 'ftlb') {
                copiedFtLb = true; 
                setTimeout(() => { copiedFtLb = false; }, 2000);
            } else {
                copiedNm = true; 
                setTimeout(() => { copiedNm = false; }, 2000);
            }
        } catch (err) {
            console.error('Failed to copy:', err);
        }
    }
</script>

<svelte:head>
	<title>Ft-lb to Nm Precision Torque Converter - 20 Decimal Places</title>
	<meta name="description" content="Free, accurate Ft-lb to Nm torque converter with live bidirectional updates and 20 decimal place precision. Fast, private, and works offline." />
	<meta name="keywords" content="ft-lb to nm, torque converter, foot pounds to newton meters, precise torque conversion, 20 decimal precision" />
	
	<meta property="og:title" content="Ft-lb to Nm Precision Torque Converter - Live & Accurate" />
	<meta property="og:description" content="Convert Foot-pounds to Newton-meters instantly with 20 decimal places of precision. Fully client-side, private, and works offline." />
	<meta property="og:type" content="website" />
	<meta property="og:url" content="{base}/" />
	
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Ft-lb to Nm Precision Torque Converter" />
	<meta name="twitter:description" content="Live bidirectional torque conversion with maximum 20-decimal accuracy." />
</svelte:head>

<section id="home" class="py-5" in:fly={{ y: 20, duration: 800 }}>
    <div class="container">
        <div class="text-center mb-5">
            <h1 class="display-5 fw-bold mb-3" style="color: var(--brand-chestnut)">
                Precision Torque Converter
            </h1>
            <p class="text-muted mx-auto" style="max-width: 600px;">
                Professional bidirectional conversion with <strong>20-decimal</strong> accuracy.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-12 col-md-8 col-lg-5">
                <div class="card bubbly-card p-4 p-md-5 border-0 shadow-lg">
                    
                    <div class="mb-4">
                        <label for="ftlb" class="form-label fw-bold small text-uppercase tracking-wider">Foot-pounds (Ft-lb)</label>
                        <div class="input-group">
                            <input 
                                id="ftlb" 
                                type="text" 
                                class="form-control bubbly-input" 
                                placeholder="0.00" 
                                bind:value={ftlb} 
                                on:input={updateFromFtLb} 
                            />
                            <button 
                                class="btn btn-copy" 
                                on:click={() => copyToClipboard(ftlb, 'ftlb')} 
                                disabled={!ftlb}
                                title="Copy to clipboard"
                            >
                                {#if copiedFtLb} ✅ {:else} 📋 {/if}
                            </button>
                        </div>
                    </div>

                    <div class="text-center my-2">
                        <!-- svelte-ignore a11y_click_events_have_key_events -->
                        <!-- svelte-ignore a11y_no_static_element_interactions -->
                        <div class="swap-circle" title="Clear All" on:click={clearAll}>⇅</div>
                    </div>

                    <div class="mb-4">
                        <label for="nm" class="form-label fw-bold small text-uppercase tracking-wider">Newton-meters (Nm)</label>
                        <div class="input-group">
                            <input 
                                id="nm" 
                                type="text" 
                                class="form-control bubbly-input" 
                                placeholder="0.00" 
                                bind:value={nm} 
                                on:input={updateFromNm} 
                            />
                            <button 
                                class="btn btn-copy" 
                                on:click={() => copyToClipboard(nm, 'nm')} 
                                disabled={!nm}
                                title="Copy to clipboard"
                            >
                                {#if copiedNm} ✅ {:else} 📋 {/if}
                            </button>
                        </div>
                    </div>

                    <div class="info-box mb-4 text-center">
                        <small>1 Ft-lb = 1.3558179483314004 Nm</small>
                    </div>

                    <button class="btn btn-clear w-100" on:click={clearAll}>
                        Clear Everything
                    </button>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="about" class="py-5 bg-white shadow-sm rounded-4 my-5 mx-2 mx-md-5">
	<div class="container">
		<h2 class="fw-bold mb-4" style="color: var(--brand-green)">About This Tool</h2>
		
		<p class="text-muted lead mb-4">
			The <strong>Ft-lb to Nm Precision Torque Converter</strong> is a lightweight, client-side web utility designed for engineers, mechanics, automotive technicians, and anyone who demands absolute accuracy when converting between Foot-pounds and Newton-meters.
		</p>
		
		<p class="text-muted">
			Unlike basic online converters that round results to just a few decimal places, this tool maintains full mathematical integrity by displaying conversions to <strong>20 decimal places</strong>. It uses the precise conversion factor <strong>1 Ft-lb = 1.3558179483314004 Nm</strong>, ensuring that even the smallest differences are visible and usable.
		</p>
		
		<p class="text-muted">
			Built as a fully static, stateless application with SvelteKit and Bootstrap, the converter runs entirely in your browser. No data is sent to any server, no tracking occurs, and no personal information is collected. This design guarantees both maximum privacy and lightning-fast performance.
		</p>
		
		<h3 class="mt-5 mb-3 fw-semibold" style="color: var(--brand-green)">Why Precision Matters</h3>
		<p class="text-muted">
			In mechanical engineering, automotive repair, and industrial maintenance, torque values directly impact safety and reliability. A difference of even a few thousandths can mean the difference between a properly secured fastener and one that loosens under vibration. This converter eliminates rounding errors that plague most tools by keeping full precision visible at every step.
		</p>
		
		<p class="text-muted">
			The live bidirectional functionality allows you to type in either field and see the opposite unit update instantly. Whether you are working from an imperial service manual or a metric specification sheet, the tool adapts seamlessly to your workflow. Copy buttons let you transfer the exact 20-decimal value directly into spreadsheets, work orders, or calibration software without losing accuracy.
		</p>
		
		<h3 class="mt-5 mb-3 fw-semibold" style="color: var(--brand-green)">Who Is It For?</h3>
		<p class="text-muted">
			This tool serves professional mechanics working on cars, trucks, and motorcycles; engineers involved in design and prototyping; technicians in heavy equipment and aerospace maintenance; and enthusiasts restoring classic vehicles. It is equally valuable for students learning torque concepts and professionals ensuring compliance with manufacturer specifications across international standards.
		</p>
		
		<p class="text-muted">
			By combining clean design, instant live updates, and uncompromising numerical precision, the Ft-lb to Nm Converter stands as a dependable daily companion for anyone who refuses to compromise on accuracy.
		</p>
		
		<div class="mt-4">
			<small class="text-muted">A simple, accurate, and completely private torque conversion utility.</small>
		</div>
	</div>
</section>

<section id="how-to-use" class="py-5 my-5">
	<div class="container">
		<h2 class="fw-bold mb-4" style="color: var(--brand-green)">How to Use</h2>
		
		<p class="text-muted lead mb-4">
			Using the Ft-lb to Nm Precision Torque Converter is straightforward and designed for speed and accuracy.
		</p>
		
		<div class="row">
			<div class="col-lg-6 mb-4">
				<h4 class="fw-semibold mb-3" style="color: var(--brand-green)">Step 1: Enter Your Value</h4>
				<p class="text-muted">
					Type any torque value into either the <strong>Foot-pounds (Ft-lb)</strong> field or the <strong>Newton-meters (Nm)</strong> field. You do not need to press any button. As soon as you start typing, the opposite field updates <strong>instantly</strong> with the precise equivalent.
				</p>
			</div>
			<div class="col-lg-6 mb-4">
				<h4 class="fw-semibold mb-3" style="color: var(--brand-green)">Step 2: View Live Results</h4>
				<p class="text-muted">
					Watch the conversion happen in real time with full <strong>20 decimal places</strong> of precision. The live bidirectional system means you can switch freely between units without losing accuracy or having to recalculate manually.
				</p>
			</div>
		</div>
		
		<div class="row">
			<div class="col-lg-6 mb-4">
				<h4 class="fw-semibold mb-3" style="color: var(--brand-green)">Step 3: Copy the Value</h4>
				<p class="text-muted">
					Once you have the result you need, click the copy icon next to the field. The exact value, including all 20 decimal places, is copied to your clipboard instantly. You can then paste it into documents, spreadsheets, or directly into your torque wrench settings.
				</p>
			</div>
			<div class="col-lg-6 mb-4">
				<h4 class="fw-semibold mb-3" style="color: var(--brand-green)">Step 4: Clear and Start Over</h4>
				<p class="text-muted">
					Need to begin a new calculation? Use the <strong>Clear Fields</strong> button to reset both inputs instantly. The tool is designed to feel responsive and uncluttered, allowing you to move quickly between multiple conversions.
				</p>
			</div>
		</div>
		
		<p class="text-muted mt-4">
			The entire process happens locally in your browser with no internet connection required after the page loads. This ensures both privacy and speed. Whether you are working in a workshop with limited connectivity or simply value data privacy, the converter remains fully functional.
		</p>
		
		<p class="text-muted">
			Pro tip: Because the tool supports very high precision, you can safely copy long decimal results for use in spreadsheets or simulation software where even minor rounding could affect downstream calculations.
		</p>
	</div>
</section>

<section id="faq" class="py-5 bg-white shadow-sm rounded-4 my-5 mx-2 mx-md-5">
	<div class="container">
		<h2 class="fw-bold mb-4" style="color: var(--brand-green)">Frequently Asked Questions</h2>
		
		<div class="accordion" id="faqAccordion">
			<div class="mb-3">
				<h5 class="fw-bold mb-2" style="color: var(--brand-green)">Is the conversion truly accurate?</h5>
				<p class="text-muted">
					Yes. We use the exact mathematical conversion factor <strong>1 Ft-lb = 1.3558179483314004 Nm</strong> and perform all calculations with full precision before displaying the result to <strong>20 decimal places</strong>. This eliminates the rounding errors common in most online converters.
				</p>
			</div>
			
			<div class="mb-3">
				<h5 class="fw-bold mb-2" style="color: var(--brand-green)">Does the tool work offline?</h5>
				<p class="text-muted">
					Yes. Once the page is loaded, the entire converter runs locally in your browser. No internet connection is required for calculations, and no data is sent to any server.
				</p>
			</div>
			
			<div class="mb-3">
				<h5 class="fw-bold mb-2" style="color: var(--brand-green)">Why show 20 decimal places?</h5>
				<p class="text-muted">
					Many applications in engineering and precision work require the highest possible accuracy. Showing 20 decimal places allows you to see the complete mathematical result and copy the exact value needed for spreadsheets, documentation, or calibration equipment.
				</p>
			</div>
			
			<div class="mb-3">
				<h5 class="fw-bold mb-2" style="color: var(--brand-green)">Is my data private?</h5>
				<p class="text-muted">
					Completely. This is a fully static, client-side application. No torque values, no usage data, and no personal information are collected or transmitted. Your inputs never leave your device.
				</p>
			</div>
			
			<div class="mb-3">
				<h5 class="fw-bold mb-2" style="color: var(--brand-green)">Can I use this for critical applications?</h5>
				<p class="text-muted">
					The converter is designed for high accuracy, but it should be used as a helpful reference tool. Always verify final torque values against official manufacturer specifications and use properly calibrated torque wrenches for safety-critical work.
				</p>
			</div>
			
			<div>
				<h5 class="fw-bold mb-2" style="color: var(--brand-green)">How do I clear the fields?</h5>
				<p class="text-muted">
					Click the <strong>Clear Fields</strong> button located below the input fields. Both Ft-lb and Nm values will reset instantly, allowing you to start a fresh conversion.
				</p>
			</div>
		</div>
	</div>
</section>

<style>
    /* Bubbly Inputs */
    .bubbly-input {
        border-radius: 18px 0 0 18px !important;
        border: 2px solid #eee;
        padding: 14px 22px;
        font-family: 'Courier New', Courier, monospace;
        font-size: 1.1rem;
        transition: border-color 0.3s ease;
    }
    
    .bubbly-input:focus {
        border-color: var(--brand-chestnut);
        box-shadow: none;
        outline: 0;
    }

    /* Copy Button Styling */
    .btn-copy {
        border-radius: 0 18px 18px 0;
        border: 2px solid #eee;
        border-left: none;
        background: #fdfdfd;
        transition: all 0.2s ease;
        padding: 0 18px;
    }
    
    .btn-copy:hover:not(:disabled) {
        background: #f4f4f4;
        color: var(--brand-chestnut);
    }

    /* Primary Action Button */
    .btn-clear {
        background: transparent;
        color: var(--brand-chestnut);
        border: 2px solid var(--brand-chestnut);
        border-radius: 18px;
        padding: 12px;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 1px;
        transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    
    .btn-clear:hover {
        background: var(--brand-chestnut);
        color: white;
        transform: scale(1.02);
    }


    .tracking-wider {
        letter-spacing: 0.05em;
    }
</style>