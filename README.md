
LegalShield AI 🛡️⚖️

Automated Indonesian Contract Audit & Risk Analysis Powered by AI

🔗 Live Demo: https://verifai-id.vercel.app/

LegalShield AI is an open-source legal-tech web application designed to audit contract documents and identify legal or financial risks under Indonesian law. Built to bridge the regional gap in AI legal tooling, it enables Indonesian founders, freelancers, UMKM (SMEs), and legal practitioners to upload contract files and receive structured risk assessments in Bahasa Indonesia.

✨ Key Features

• Indonesian Legal Framework Audit: Evaluates contract clauses against core Indonesian legal principles, including KUHPerdata (Articles 1320 & 1338), UU Cipta Kerja (Manpower Law), UU ITE (Electronic Information and Transactions), and the Principle of Proportionality (Asas Proporsionalitas).
• Direct File Upload & Multimodal Analysis: Supports uploading contract documents directly in the browser for automated clause extraction and deep legal auditing.
• Structured Audit Report: Generates clear risk statuses (AMAN, WASPADA, BAHAYA), executive summaries, itemized Red Flags quoting original contract clauses, hidden cost detection, and actionable revision recommendations.
• PDF Report Export: Built-in PDF generation (jsPDF & html2canvas) to save and share audit results offline.
• Zero-Friction Web Deployment: Continuously deployed via Vercel with integrated analytics for instant browser access.

🛠️ Tech Stack

• Frontend: React 18, TypeScript, Vite
• UI & Markdown Rendering: Lucide React, react-markdown
• Document & PDF Export: jspdf, html2canvas
• AI Engine: Google Generative AI SDK (@google/generative-ai)
• Hosting & Analytics: Vercel & @vercel/analytics

📂 Project Structure

Show Code
<img width="839" height="226" alt="diagram" src="https://github.com/user-attachments/assets/efeed323-a64f-4f5b-9366-e74d9da3ccef" />
<svg class="dark " xmlns="http://www.w3.org/2000/svg" viewBox="0 0 838.8 226" width="838.8" height="226" id="mc9c2a5__root" data-diagram-type="ascii"><style>.mercat text{font-family:'Google Sans',Roboto,Arial,sans-serif;fill:var(--m-text);dominant-baseline:central}.mercat .m-edge .m-path{fill:none;stroke:var(--m-line);stroke-width:1.5px}.mercat .m-note .m-label{fill:var(--m-note-text)}.mercat .t-label{font-size:13px;font-weight:500}#mc9c2a5__root{--m-text:#1f1f1f;--m-line:#80868b;--m-note-text:#1f1f1f}#mc9c2a5__root.dark{--m-text:#e3e3e3;--m-line:#ababab;--m-note-text:#e3e3e3}#mc9c2a5__root .bus-line{fill:none;stroke:var(--m-line);stroke-width:1.5px;stroke-linecap:round;stroke-linejoin:round}#mc9c2a5__root .annotation-text{fill:var(--m-text);font-size:13px;font-weight:500;white-space:pre}#mc9c2a5__root text{font-family:Google Sans Mono, Roboto Mono, monospace}</style><g class="mercat mercat-ascii"><g class="m-edge" id="mc9c2a5__edge__pt__a1__0" data-role="connector"><line x1="19.25" y1="47" x2="36.25" y2="47" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__a3__0" data-role="connector"><line x1="19.25" y1="69" x2="36.25" y2="69" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__a4__0" data-role="connector"><line x1="53.25" y1="91" x2="70.25" y2="91" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__a6__0" data-role="connector"><line x1="19.25" y1="113" x2="36.25" y2="113" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__a8__0" data-role="connector"><line x1="19.25" y1="135" x2="36.25" y2="135" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__a10__0" data-role="connector"><line x1="19.25" y1="157" x2="36.25" y2="157" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__a12__0" data-role="connector"><line x1="19.25" y1="179" x2="36.25" y2="179" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__a14__0" data-role="connector"><line x1="19.25" y1="201" x2="36.25" y2="201" class="m-path bus-line"/></g><g class="m-edge" id="mc9c2a5__edge__pt__pt__0" data-role="connector"><line x1="19.25" y1="47" x2="19.25" y2="201" class="m-path bus-line"/></g><g class="m-node m-note" id="mc9c2a5__note__a0" data-role="annotation"><text x="15" y="25" class="m-label t-label annotation-text" text-anchor="start">legalshield-ai/</text></g><g class="m-node m-note" id="mc9c2a5__note__a1" data-role="annotation"><text x="49" y="47" class="m-label t-label annotation-text" text-anchor="start">components/</text></g><g class="m-node m-note" id="mc9c2a5__note__a2" data-role="annotation"><text x="270" y="47" class="m-label t-label annotation-text" text-anchor="start"># Reusable UI components for file upload, audit cards, and PDF export</text></g><g class="m-node m-note" id="mc9c2a5__note__a3" data-role="annotation"><text x="49" y="69" class="m-label t-label annotation-text" text-anchor="start">services/</text></g><g class="m-node m-note" id="mc9c2a5__note__a4" data-role="annotation"><text x="83" y="91" class="m-label t-label annotation-text" text-anchor="start">geminiService.tsx</text></g><g class="m-node m-note" id="mc9c2a5__note__a5" data-role="annotation"><text x="270" y="91" class="m-label t-label annotation-text" text-anchor="start"># Multimodal document processing &amp; Indonesian legal audit prompt engine</text></g><g class="m-node m-note" id="mc9c2a5__note__a6" data-role="annotation"><text x="49" y="113" class="m-label t-label annotation-text" text-anchor="start">App.tsx</text></g><g class="m-node m-note" id="mc9c2a5__note__a7" data-role="annotation"><text x="270" y="113" class="m-label t-label annotation-text" text-anchor="start"># Main application layout and state management</text></g><g class="m-node m-note" id="mc9c2a5__note__a8" data-role="annotation"><text x="49" y="135" class="m-label t-label annotation-text" text-anchor="start">index.tsx</text></g><g class="m-node m-note" id="mc9c2a5__note__a9" data-role="annotation"><text x="270" y="135" class="m-label t-label annotation-text" text-anchor="start"># Application entry point</text></g><g class="m-node m-note" id="mc9c2a5__note__a10" data-role="annotation"><text x="49" y="157" class="m-label t-label annotation-text" text-anchor="start">types.ts</text></g><g class="m-node m-note" id="mc9c2a5__note__a11" data-role="annotation"><text x="270" y="157" class="m-label t-label annotation-text" text-anchor="start"># TypeScript interfaces and type definitions</text></g><g class="m-node m-note" id="mc9c2a5__note__a12" data-role="annotation"><text x="49" y="179" class="m-label t-label annotation-text" text-anchor="start">metadata.json</text></g><g class="m-node m-note" id="mc9c2a5__note__a13" data-role="annotation"><text x="270" y="179" class="m-label t-label annotation-text" text-anchor="start"># Project metadata configuration</text></g><g class="m-node m-note" id="mc9c2a5__note__a14" data-role="annotation"><text x="49" y="201" class="m-label t-label annotation-text" text-anchor="start">vite.config.ts</text></g><g class="m-node m-note" id="mc9c2a5__note__a15" data-role="annotation"><text x="270" y="201" class="m-label t-label annotation-text" text-anchor="start"># Vite bundler configuration</text></g></g></svg>

🚀 Getting Started (Local Development)

1. Clone the repository:bash
git clone https://github.com/manukau/legalshield-ai.git
cd legalshield-ai/legalshield-ai

2. Install dependencies:bash
npm install

3. Configure environment variables:
Create a .env.local file in the project directory (legalshield-ai/legalshield-ai/) and add your API key:
VITE_API_KEY=your_api_key_here

4. Start the development server:bash
npm run dev

5. Build for production:bash
npm run build

⚠️ Disclaimer

LegalShield AI provides automated preliminary contract analysis for informational and educational purposes only. It does not constitute formal legal advice and should not replace consultation with a licensed Indonesian advocate (Advokat).

📄 License

This project is open-source and available under the MIT License.
