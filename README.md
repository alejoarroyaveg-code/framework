# framework
<?php

namespace App\Http\Controllers;

use App\Models\Document; // Assumes a document model for DB interaction
use Illuminate\Http\Request;

class DocumentController extends Controller
{
    /**
     * Display a list of documents.
     */
    public function index()
    {
        $documents = Document::all(); // Get all documents from the database

        return view('documents.index', compact('documents'));
    }

    /**
     * Store a new document.
     */
    public function store(Request $request)
    {
        $document = new Document;
        $document->name = $request->input('name');
        $document->file_url = $request->input('file_url');
        $document->save(); // Save the new document to the database

        return redirect()->route('documents.index')->with('success', 'Document created successfully.');
    }
}
