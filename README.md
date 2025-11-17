import React from 'react';
import { CloudUploadIcon } from '../constants';

interface DeploymentInfoModalProps {
  onClose: () => void;
}

const DeploymentInfoModal: React.FC<DeploymentInfoModalProps> = ({ onClose }) => {
  return (
    <div className="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50" onClick={onClose}>
      <div className="bg-slate-800 rounded-xl shadow-2xl w-full max-w-lg p-6 border border-slate-700" onClick={e => e.stopPropagation()}>
        <div className="flex items-start gap-4">
          <div className="p-2 bg-slate-700 rounded-full">
            <CloudUploadIcon className="w-8 h-8 text-teal-400"/>
          </div>
          <div>
            <h2 className="text-2xl font-bold text-white">How to Share Your App</h2>
            <p className="text-slate-400 mt-2">
              To invite members, you need a public, shareable link. Your current link is on a private 'localhost', which only works on your computer.
            </p>
          </div>
        </div>
        
        <div className="mt-6 space-y-4 text-slate-300">
            <h3 className="text-lg font-semibold text-white">Follow these steps to deploy your app for free:</h3>
            <div className="space-y-3 pl-4 border-l-2 border-slate-700">
                <div>
                    <h4 className="font-semibold">1. Upload Code to GitHub</h4>
                    <p className="text-sm text-slate-400">If your code isn't already there, upload it to a new repository on <a href="https://github.com" target="_blank" rel="noopener noreferrer" className="text-teal-400 hover:underline">GitHub</a>.</p>
                </div>
                 <div>
                    <h4 className="font-semibold">2. Deploy with Vercel or Netlify</h4>
                    <p className="text-sm text-slate-400">Sign up for a free account on a service like <a href="https://vercel.com" target="_blank" rel="noopener noreferrer" className="text-teal-400 hover:underline">Vercel</a> or <a href="https://netlify.com" target="_blank" rel="noopener noreferrer" className="text-teal-400 hover:underline">Netlify</a>. Connect your GitHub account and import the repository.</p>
                </div>
                 <div>
                    <h4 className="font-semibold">3. Get Your Public Link</h4>
                    <p className="text-sm text-slate-400">The service will automatically build and deploy your app, giving you a public URL (e.g., <code className="bg-slate-700 px-1 rounded-sm text-sm">your-app.vercel.app</code>). This is the link you can share!</p>
                </div>
            </div>
        </div>

        <div className="flex justify-end mt-6">
            <button
                type="button"
                onClick={onClose}
                className="px-5 py-2.5 rounded-md text-sm font-semibold text-white bg-teal-600 hover:bg-teal-500 transition-colors"
                >
                Got It
            </button>
        </div>
      </div>
    </div>
  );
};

export default DeploymentInfoModal;
