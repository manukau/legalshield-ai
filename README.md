LegalShield AI 🛡️⚖️

🔗 **Live Demo:** https://verifai-id.vercel.app/
Automated Indonesian Contract Analysis Powered by AI
LegalShield AI is an open-source legal-tech web application designed to analyze, review, and identify potential legal risks in contracts governed by Indonesian law (KUHPerdata and local statutory regulations). Built to bridge the regional gap in AI legal tooling, it enables Indonesian founders, freelancers, UMKM (SMEs), and legal practitioners to perform fast preliminary contract assessments in Bahasa Indonesia.

✨ Key Features

• Indonesian Legal Framework Focus: Tailored specifically to evaluate clauses against Indonesian civil and contract law principles.
• Automated Risk & Clause Detection: Highlights unfavorable terms, missing standard protections, and potential compliance gaps.
• Instant Web Interface: Accessible directly in the browser without complex local installation via continuous Vercel deployment.
• Modular TypeScript Architecture: Clean separation between UI components (components/), AI/business logic (services/), and strict data contracts (types.ts) for easy customization and extensibility.

🛠️ Tech Stack

• Framework: React + TypeScript
• Build Tool: Vite
• Deployment: Vercel

📂 Project Structure

Show Code
Download diagram SVG

🚀 Getting Started (Local Development)

1. Clone the repository:bash
git clone https://github.com/manukau/legalshield-ai.git
cd legalshield-ai/legalshield-ai
Use code with caution.
2. Install dependencies:bash
npm install
Use code with caution.
3. Configure environment variables:
Create a .env.local file in the project directory and add your required AI API key (e.g., VITE_API_KEY or the variable name used in services/).
4. Start the development server:bash
npm run dev
Use code with caution.

⚠️ Disclaimer

LegalShield AI provides automated preliminary contract analysis for informational and educational purposes only. It does not constitute formal legal advice and should not replace consultation with a licensed Indonesian advocate (Advokat).

📄 License

This project is open-source and available under the MIT License.
